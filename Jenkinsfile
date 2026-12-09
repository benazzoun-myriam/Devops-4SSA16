pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'docker.io'
        IMAGE_NAME      = 'backend-app'
        IMAGE_TAG       = 'latest'
        DOCKER_CREDS_ID = 'docker-registry-creds'
        DOCKER_NETWORK  = 'app-network'
        MYSQL_CONTAINER = 'mysql'
        APP_CONTAINER   = 'backend-app'
        MYSQL_DB        = 'test_db'
        MYSQL_ROOT_PASS = 'root'
    }

    stages {
        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean test package'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        TARGET_IMAGE="\$DOCKER_USER/${IMAGE_NAME}:${IMAGE_TAG}"
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} "\$TARGET_IMAGE"
                        echo "\$DOCKER_PASS" | docker login ${DOCKER_REGISTRY} -u "\$DOCKER_USER" --password-stdin

                        ATTEMPT=1
                        MAX_ATTEMPTS=3
                        until docker push "\$TARGET_IMAGE"; do
                            if [ "\$ATTEMPT" -ge "\$MAX_ATTEMPTS" ]; then
                                echo "Docker push failed after \$MAX_ATTEMPTS attempts"
                                exit 1
                            fi
                            echo "Docker push attempt \$ATTEMPT failed, retrying in 10s..."
                            ATTEMPT=\$((ATTEMPT + 1))
                            sleep 10
                        done
                    """
                }
            }
        }

        stage('Deploiement MySQL') {
            steps {
                sh """
                    docker network inspect ${DOCKER_NETWORK} >/dev/null 2>&1 || docker network create ${DOCKER_NETWORK}
                    if [ "\$(docker ps -aq -f name=^/${MYSQL_CONTAINER}\$)" ]; then
                        docker rm -f ${MYSQL_CONTAINER}
                    fi
                    docker run -d \\
                        --name ${MYSQL_CONTAINER} \\
                        --network ${DOCKER_NETWORK} \\
                        -e MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASS} \\
                        -e MYSQL_DATABASE=${MYSQL_DB} \\
                        -p 3306:3306 \\
                        mysql:8.0
                """
            }
        }

        stage('Deploiement backend-app') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        TARGET_IMAGE="\$DOCKER_USER/${IMAGE_NAME}:${IMAGE_TAG}"
                        echo "\$DOCKER_PASS" | docker login ${DOCKER_REGISTRY} -u "\$DOCKER_USER" --password-stdin
                        docker pull "\$TARGET_IMAGE"
                        docker tag "\$TARGET_IMAGE" ${IMAGE_NAME}:${IMAGE_TAG}

                        if [ "\$(docker ps -aq -f name=^/${APP_CONTAINER}\$)" ]; then
                            docker stop ${APP_CONTAINER} || true
                            docker rm -f ${APP_CONTAINER}
                        fi

                        docker run -d \\
                            --name ${APP_CONTAINER} \\
                            --network ${DOCKER_NETWORK} \\
                            -e SPRING_DATASOURCE_URL="jdbc:mysql://${MYSQL_CONTAINER}:3306/${MYSQL_DB}?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \\
                            -e SPRING_DATASOURCE_USERNAME=root \\
                            -e SPRING_DATASOURCE_PASSWORD=${MYSQL_ROOT_PASS} \\
                            -p 8080:8080 \\
                            ${IMAGE_NAME}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Verification avec logs') {
            steps {
                sh """
                    sleep 12
                    docker ps
                    docker logs ${APP_CONTAINER}
                """
            }
        }
    }

    post {
        always {
            sh "docker logout ${DOCKER_REGISTRY} || true"
        }
    }
}
