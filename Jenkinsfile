pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t simple-docker-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running simple test...'
                sh '''
                    docker run -d -p 5000:5000 --name test-container simple-docker-app
                    sleep 5
                    curl -f http://localhost:5000 || (docker logs test-container && exit 1)
                    docker stop test-container
                    docker rm test-container
                '''
            }
        }

        stage('Push to DockerHub') {
            when {
                expression { return currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                echo 'Pushing image to DockerHub...'
                // Add your docker login + push commands here
            }
        }

        stage('Deploy') {
            when {
                expression { return currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                echo 'Deploying app...'
                // Add your deployment steps here
            }
        }
    }
}
