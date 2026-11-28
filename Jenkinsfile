pipeline {
    agent any
    environment {
        IMAGE    = "monishasridhar/docker-repo"
        APP_NAME = "kanban"
    }
    options { timestamps(); disableConcurrentBuilds() }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.TAG = "${env.BUILD_NUMBER}-${env.GIT_SHA}"
                }
            }
        }
        stage('Docker Build & Tag') {
            steps { sh 'docker build -t $IMAGE:$TAG .' }
        }
        stage('Registry Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push $IMAGE:$TAG
                      docker logout
                    '''
                }
            }
        }
        stage('Deploy to EC2 (Blue-Green)') {
            steps {
                script {
                    def blueUp = sh(script: "docker ps -q --filter name=^${APP_NAME}-blue\$", returnStdout: true).trim()
                    env.OLD_COLOR = blueUp ? 'blue'  : 'green'
                    env.NEW_COLOR = blueUp ? 'green' : 'blue'
                    env.NEW_PORT  = (env.NEW_COLOR == 'blue') ? '8081' : '8082'
                }
                sh '''
                  docker rm -f $APP_NAME-$NEW_COLOR 2>/dev/null || true
                  docker pull $IMAGE:$TAG
                  docker run -d --name $APP_NAME-$NEW_COLOR \
                    -p $NEW_PORT:8080 \
                    --memory=256m --memory-swap=256m --cpus=0.5 \
                    --restart unless-stopped \
                    $IMAGE:$TAG
                '''
            }
        }
        stage('Health Check') {
            steps {
                sh '''
                  for i in $(seq 1 12); do
                    S=$(docker inspect --format '{{.State.Health.Status}}' $APP_NAME-$NEW_COLOR)
                    echo "Attempt $i: health=$S"
                    if [ "$S" = "healthy" ] && curl -fs http://localhost:$NEW_PORT/ >/dev/null; then
                      echo "New container is healthy"; exit 0
                    fi
                    sleep 5
                  done
                  echo "HEALTH CHECK FAILED"
                  docker logs --tail 50 $APP_NAME-$NEW_COLOR
                  exit 1
                '''
            }
        }
        stage('Switch Traffic') {
            steps {
                sh '''
                  echo "proxy_pass http://127.0.0.1:$NEW_PORT;" | sudo /usr/bin/tee /etc/nginx/upstream.conf
                  sudo /usr/sbin/nginx -t && sudo /usr/sbin/nginx -s reload
                  sleep 3
                  curl -fs http://localhost/ >/dev/null
                  docker rm -f $APP_NAME-$OLD_COLOR 2>/dev/null || true
                  echo "LIVE: $IMAGE:$TAG on $NEW_COLOR ($NEW_PORT)"
                '''
            }
        }
    }
    post {
        success { echo "DEPLOYMENT SUCCESS: ${env.TAG}" }
        failure {
            echo "DEPLOYMENT FAILED - rollback: old container keeps serving"
            sh 'docker rm -f $APP_NAME-$NEW_COLOR 2>/dev/null || true'
        }
        always { sh 'docker image prune -f' }
    }
}
