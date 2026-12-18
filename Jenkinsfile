
pipeline {
    agent any

    environment {
        REGISTRY = 'localhost:8083'
        IMAGE_TAG = "${BUILD_NUMBER}"
        COMPOSE_PROJECT_NAME = 'myapp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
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
                    for svc in backend frontend; do
                        docker build \
                          -t $REGISTRY/myapp-$svc:$IMAGE_TAG \
                          -t $REGISTRY/myapp-$svc:latest \
                          ./$svc
                    done
                '''
            }
        }

        stage('Push to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    )
                ]) {
                    sh '''
                        echo "$NEXUS_PASS" | docker login $REGISTRY \
                          -u "$NEXUS_USER" --password-stdin

                        for svc in backend frontend; do
                            docker push $REGISTRY/myapp-$svc:$IMAGE_TAG
                            docker push $REGISTRY/myapp-$svc:latest
                        done
                    '''
                }
            }
        }

        stage('Save Previous Version') {
            steps {
                sh '''
                    rm -f previous_tag.txt

                    if docker inspect myapp-backend >/dev/null 2>&1; then
                        IMAGE=$(docker inspect -f '{{.Config.Image}}' myapp-backend)
                        PREVIOUS_TAG="${IMAGE##*:}"

                        echo "$PREVIOUS_TAG" > previous_tag.txt
                        echo "Previous version: $PREVIOUS_TAG"
                    else
                        echo "No previous backend deployment found."
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    ),
                    string(
                        credentialsId: 'db-password',
                        variable: 'DB_PASSWORD'
                    ),
                    string(
                        credentialsId: 'db-root-password',
                        variable: 'DB_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$NEXUS_PASS" | docker login $REGISTRY \
                          -u "$NEXUS_USER" --password-stdin

                        docker compose \
                          up -d --pull always --no-deps backend frontend
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    ok=0

                    for i in $(seq 1 30); do
                        if curl -fs http://myapp-frontend/api/health; then
                            ok=1
                            break
                        fi
                        sleep 3
                    done

                    [ $ok -eq 1 ] || {
                        echo "Health check failed"
                        exit 1
                    }

                    echo "Health check passed"

                    curl -fs http://myapp-frontend/api/articles
                    echo

                    curl -fs http://nginx/api/health
                    echo
                '''
            }
        }
    }

    post {
        failure {
            sh '''
                echo "Deployment failed. Starting rollback..."

                if [ -f previous_tag.txt ]; then
                    PREVIOUS_TAG=$(cat previous_tag.txt)

                    if [ -n "$PREVIOUS_TAG" ]; then
                        echo "Rolling back to version: $PREVIOUS_TAG"

                        IMAGE_TAG="$PREVIOUS_TAG" docker compose \
                          up -d --pull always --no-deps backend frontend

                        echo "Rollback command completed."
                    fi
                else
                    echo "No previous version available for rollback."
                fi
            '''

            sh 'docker logs --tail 50 myapp-backend || true'
        }

        always {
            sh 'docker logout localhost:8083 || true'
        }
    }
}
