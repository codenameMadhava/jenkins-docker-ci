pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('app') {
                    sh 'npm install'
                }
            }
        }

        stage('Run Tests') {
            steps {
                dir('app') {
                    sh 'npm test'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ci-demo:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop ci-demo || true
                docker rm ci-demo || true
                docker run -d -p 3000:3000 --name ci-demo ci-demo:latest
                '''
            }
        }
    }
}
