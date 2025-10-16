pipeline {
    agent any

    environment {
        IMAGE_NAME = "html-cicd-demo"
        VERSION = "1.0"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/html-cicd-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${VERSION}")
                }
            }
        }

        stage('Run Container') {
            steps {
                sh "docker run -d -p 9090:80 ${IMAGE_NAME}:${VERSION}"
            }
        }
    }
}