pipeline {
    agent any

    environment {
        DOCKER_IMAGE     = "your-dockerhub-username/your-app-name"
        DOCKER_REGISTRY  = "https://index.docker.io/v1/"
        DOCKER_CREDS     = credentials('dockerhub-credentials')
        IMAGE_TAG        = "${env.TAG_NAME ?: env.BUILD_NUMBER}"
    }

    triggers {
        // Triggers pipeline when a new tag/release is pushed
        githubPush()
    }

    stages {

        // ---------------------------------------------------
        stage('Checkout Code') {
        // ---------------------------------------------------
            steps {
                checkout scm
                script {
                    // Capture the release tag
                    env.RELEASE_TAG = sh(
                        script: "git describe --tags --exact-match 2>/dev/null || echo 'no-tag'",
                        returnStdout: true
                    ).trim()
                    echo "Building for release tag: ${env.RELEASE_TAG}"
                }
            }
        }

        // ---------------------------------------------------
        stage('Validate Release Tag') {
        // ---------------------------------------------------
            steps {
                script {
                    if (env.RELEASE_TAG == 'no-tag') {
                        error("No release tag found. Aborting build — only tagged releases trigger this pipeline.")
                    }
                    echo "Valid release tag detected: ${env.RELEASE_TAG}"
                }
            }
        }

        // ---------------------------------------------------
        stage('Run Tests') {
        // ---------------------------------------------------
            steps {
                sh './mvnw clean test'        // adjust to your build tool
                // sh 'npm test'              // for Node.js
                // sh 'pytest'               // for Python
            }
        }

        // ---------------------------------------------------
        stage('Build Application') {
        // ---------------------------------------------------
            steps {
                sh './mvnw clean package -DskipTests'   // adjust to your build tool
                // sh 'npm run build'
            }
        }

        // ---------------------------------------------------
        stage('Build Docker Image') {
        // ---------------------------------------------------
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${env.RELEASE_TAG}")
                    // Also tag as latest
                    docker.build("${DOCKER_IMAGE}:latest")
                    echo "Docker image built: ${DOCKER_IMAGE}:${env.RELEASE_TAG}"
                }
            }
        }

        // ---------------------------------------------------
        stage('Push Docker Image to Registry') {
        // ---------------------------------------------------
            steps {
                script {
                    docker.withRegistry("${DOCKER_REGISTRY}", 'dockerhub-credentials') {
                        def appImage = docker.image("${DOCKER_IMAGE}:${env.RELEASE_TAG}")
                        appImage.push()

                        // Push latest tag as well
                        def latestImage = docker.image("${DOCKER_IMAGE}:latest")
                        latestImage.push()

                        echo "Pushed: ${DOCKER_IMAGE}:${env.RELEASE_TAG}"
                        echo "Pushed: ${DOCKER_IMAGE}:latest"
                    }
                }
            }
        }

        // ---------------------------------------------------
        stage('Clean Up Local Docker Images') {
        // ---------------------------------------------------
            steps {
                sh "docker rmi ${DOCKER_IMAGE}:${env.RELEASE_TAG} || true"
                sh "docker rmi ${DOCKER_IMAGE}:latest || true"
                echo "Local images cleaned up"
            }
        }
    }

    // ---------------------------------------------------
    post {
    // ---------------------------------------------------
        success {
            echo "Pipeline SUCCESS — Image ${DOCKER_IMAGE}:${env.RELEASE_TAG} pushed to registry."
        }
        failure {
            echo "Pipeline FAILED — Check logs above for errors."
        }
        always {
            // Clean workspace after every run
            cleanWs()
        }
    }
}
