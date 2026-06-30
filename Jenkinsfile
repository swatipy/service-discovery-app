pipeline {
    agent any

    environment {
        IMAGE_NAME = "swatigup/service-discovery"
        EC2_HOST = "3.15.207.131"
        CONTAINER_NAME = "service-discovery"
        PORT = "8761"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/swatipy/service-discovery.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.VERSION = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()

                    sh """
                        docker build --platform linux/amd64 \
                        -t ${IMAGE_NAME}:${env.VERSION} .

                        docker tag ${IMAGE_NAME}:${env.VERSION} ${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                script {
                    sh """
                        docker push ${IMAGE_NAME}:${env.VERSION}
                        docker push ${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ec2-user@${EC2_HOST} '

                            docker pull ${IMAGE_NAME}:${VERSION}

                            docker stop ${CONTAINER_NAME} || true
                            docker rm ${CONTAINER_NAME} || true

                            docker run -d \
                              --name ${CONTAINER_NAME} \
                              -p ${PORT}:8761 \
                              ${IMAGE_NAME}:latest
                        '
                    """
                }
            }
        }
    }
}