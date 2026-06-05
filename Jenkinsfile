pipeline {
    agent any

    environment {
        DOCKER_IMAGE  = "varu78/etp"
        DOCKER_CREDS  = 'dockerhub-credentials'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
                echo 'Code checked out successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def tag = env.TAG_NAME ?: "build-${env.BUILD_NUMBER}"
                    docker.build("${DOCKER_IMAGE}:${tag}")
                    docker.build("${DOCKER_IMAGE}:latest")
                    echo "Image built: ${DOCKER_IMAGE}:${tag}"
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    def tag = env.TAG_NAME ?: "build-${env.BUILD_NUMBER}"
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDS) {
                        docker.image("${DOCKER_IMAGE}:${tag}").push()
                        docker.image("${DOCKER_IMAGE}:latest").push()
                    }
                    echo "Pushed: ${DOCKER_IMAGE}:${tag}"
                }
            }
        }

        stage('Clean Up') {
            steps {
                script {
                    def tag = env.TAG_NAME ?: "build-${env.BUILD_NUMBER}"
                    sh "docker rmi ${DOCKER_IMAGE}:${tag} || true"
                    sh "docker rmi ${DOCKER_IMAGE}:latest || true"
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed — check logs'
        }
    }
}
