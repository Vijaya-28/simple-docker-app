pipeline {
    agent any

    environment {
        IMAGE_NAME = "simple-docker-app"
        DOCKER_HUB_USER = "yourdockerhubusername"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running simple test...'
                sh 'python app.py & sleep 5 && curl -f http://localhost:80 || exit 1'
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker tag $IMAGE_NAME $DOCKER_USER/$IMAGE_NAME:latest'
                    sh 'docker push $DOCKER_USER/$IMAGE_NAME:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying container...'
                sh 'docker stop $(docker ps -q --filter ancestor=$DOCKER_HUB_USER/$IMAGE_NAME:latest) || true'
                sh 'docker run -d -p 80:80 $DOCKER_HUB_USER/$IMAGE_NAME:latest'
            }
        }
    }
}
