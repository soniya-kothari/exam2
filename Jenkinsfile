pipeline {
    agent any

    environment {
        IMAGE_NAME = "yourname/webapp"
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/soniya-kothari/exam.git', branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${env.IMAGE_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }
    }

    post {
        always {
            echo "Build #${env.BUILD_NUMBER} completed."
        }
    }
}
