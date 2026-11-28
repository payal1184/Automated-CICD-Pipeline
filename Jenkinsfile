pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/payal1184/Automated-CICD-Pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-cicd-app .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f flask-cicd-container || true
                    docker run -d -p 5000:5000 --name flask-cicd-container flask-cicd-app
                '''
            }
        }
    }
}
