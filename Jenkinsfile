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
                sh 'node --version'
                sh 'npm --version'
                sh 'npm install'
                sh 'node -e "require(\\'./app.js\\')"'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-demo .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stop devops-demo-container || true'
                sh 'docker rm devops-demo-container || true'
                sh 'docker run -d --name devops-demo-container -p 3000:3000 devops-demo'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed.'
        }
    }
}
