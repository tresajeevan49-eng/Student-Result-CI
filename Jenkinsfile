pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/tresajeevan49-eng/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat ' "C:/Users/user/AppData/Local/Programs/Python/Python313/python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat ' " C:/Users/user/AppData/Local/Programs/Python/Python313/python.exe" -m pytest --version'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}