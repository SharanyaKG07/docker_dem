pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "sharanya0705/new_myapp:v1"
    }

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/SharanyaKG07/docker_dem.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t new_myapp .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag new_myapp sharanya0705/new_myapp:v1'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push sharanya0705/new_myapp:v1'
                }
            }
        }
    }
}