pipeline {
    agent any
    environment {
        REGISTRY  = 'localhost:8083'
        IMAGE_TAG = "${BUILD_NUMBER}"
        COMPOSE_PROJECT_NAME = 'myapp'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Application') {
            steps {
                dir('backend') {
                    sh 'npm ci'
                    sh 'node --check server.js'
                }
            }
        }
        stage('Build Docker Images') {
            steps {
                sh '''
                  for svc in backend frontend db; do
                    docker build -t $REGISTRY/myapp-$svc:$IMAGE_TAG -t $REGISTRY/myapp-$svc:latest ./$svc
                  done
                '''
            }
        }
        stage('Push to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
                      echo "$NEXUS_PASS" | docker login $REGISTRY -u "$NEXUS_USER" --password-stdin
                      for svc in backend frontend db; do
                        docker push $REGISTRY/myapp-$svc:$IMAGE_TAG
                        docker push $REGISTRY/myapp-$svc:latest
                      done
                    '''
                }
            }
        }
        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS'),
                    string(credentialsId: 'db-password', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'db-root-password', variable: 'DB_ROOT_PASSWORD')
                ]) {
                    sh '''
                      echo "$NEXUS_PASS" | docker login $REGISTRY -u "$NEXUS_USER" --password-stdin
                      for svc in backend frontend db; do
                        docker rmi $REGISTRY/myapp-$svc:$IMAGE_TAG $REGISTRY/myapp-$svc:latest || true
                      done
                      docker compose up -d --pull always --remove-orphans
                    '''
                }
            }
        }
        stage('Verify Deployment') {
            steps {
                sh '''
                  ok=0
                  for i in $(seq 1 30); do
                    if curl -fs http://myapp-frontend/api/health; then ok=1; break; fi
                    sleep 3
                  done
                  [ $ok -eq 1 ] || { echo "Health check failed"; exit 1; }
                  echo
                  curl -fs http://myapp-frontend/api/articles
                  echo
                  curl -fs http://nginx/api/health
                  echo
                '''
            }
        }
    }
    post {
        always  { sh 'docker logout localhost:8083 || true' }
        failure { sh 'docker logs --tail 50 myapp-backend || true' }
    }
}