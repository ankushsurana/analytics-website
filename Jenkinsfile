pipeline {
    agent { label 'k8s' }

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    // Rebuild master on the 25th so a release merged on another day still deploys.
    // Delete this block if you will merge into master by hand on the 25th itself.
    triggers {
        cron(env.BRANCH_NAME == 'master' ? 'H 9 25 * *' : '')
    }

    parameters {
        booleanParam(name: 'FORCE_RELEASE', defaultValue: false,
                     description: 'Deploy even if today is not the 25th (demo only)')
    }

    environment {
        IMAGE = 'ankush1223/analytics-website'
    }

    stages {
        stage('build') {
            steps {
                script {
                    env.TAG = "${env.BUILD_NUMBER}-" +
                        sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.RELEASE_DAY = sh(
                        script: '[ "$(TZ=Asia/Kolkata date +%d)" = "25" ] && echo true || echo false',
                        returnStdout: true).trim()
                }
                sh 'docker build -t $IMAGE:$TAG .'
                echo "Tag: ${env.TAG} | Today is the 25th: ${env.RELEASE_DAY}"
            }
        }

        stage('test') {
            steps {
                sh '''
                    CID=$(docker run -d -p 127.0.0.1::80 $IMAGE:$TAG)
                    trap "docker rm -f $CID" EXIT
                    PORT=$(docker port $CID 80/tcp | head -1 | awk -F: '{print $NF}')
                    curl -fsS --retry 10 --retry-delay 1 --retry-connrefused http://127.0.0.1:$PORT/ > /dev/null
                '''
            }
        }

        stage('push') {
            when { branch 'master' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$TAG
                    '''
                }
            }
        }

        stage('deploy') {
            when {
                allOf {
                    branch 'master'
                    expression { env.RELEASE_DAY == 'true' || params.FORCE_RELEASE }
                }
            }
            steps {
                sh '''
                    grep -q IMAGE_PLACEHOLDER k8s.yaml
                    sed "s|IMAGE_PLACEHOLDER|$IMAGE:$TAG|" k8s.yaml | kubectl apply -f -
                    kubectl rollout status deployment/website --timeout=120s
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true; docker rmi $IMAGE:$TAG || true'
        }
    }
}
'@
