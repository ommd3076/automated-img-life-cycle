pipeline {
    agent any

    environment {
        IMAGE_NAME = 'automated-img-life-cycle'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                bat "docker build -t %IMAGE_NAME%:%BUILD_NUMBER% ."
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running Docker container'
                bat "docker run --rm %IMAGE_NAME%:%BUILD_NUMBER%"
            }
        }
    }

    post {
        always {
            echo 'Cleaning up Docker image'
            bat "docker rmi %IMAGE_NAME%:%BUILD_NUMBER% || exit 0"
        }
        success {
            echo 'CI Pipeline completed successfully'
        }
        failure {
            echo 'CI Pipeline failed'
        }
    }
}
