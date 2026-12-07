pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('GitHub Checkout') {
            steps {
                checkout scm
                echo 'GitHub code downloaded successfully'
            }
        }

        stage('Build Information') {
            steps {
                bat '''
                echo Build Number: %BUILD_NUMBER%
                echo Build Date: %DATE%
                echo Build Time: %TIME%
                git log -1
                git rev-parse HEAD
                '''
            }
        }

        stage('Verify Files') {
            steps {
                bat 'dir /b'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Successful'
        }
        failure {
            echo 'Pipeline Failed'
        }
    }
}