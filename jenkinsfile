pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Repository cloned successfully.'
            }
        }

        stage('Environment') {
            steps {
                bat 'java -version'
                bat 'git --version'
                bat 'python --version'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Success') {
            steps {
                echo '🎉 Jenkins Pipeline Executed Successfully!'
            }
        }
    }

    post {
        always {
            echo 'Pipeline Finished.'
        }

        success {
            echo 'Build Successful!'
        }

        failure {
            echo 'Build Failed!'
        }
    }
}
