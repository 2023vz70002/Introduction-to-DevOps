pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                sh 'mkdir -p dist'
                sh 'cp calculator.py dist/calculator-1.0.0.whl'
            }
        }
    }
}
