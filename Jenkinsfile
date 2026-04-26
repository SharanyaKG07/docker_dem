pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "sharanya0705/new_myapp:v1"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t new_myapp .'
            }
        }

        stage('Tag Image') {
            steps {
                bat 'docker tag new_myapp sharanya0705/new_myapp:v1'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    bat 'echo %PASS% | docker login -u %USER% --password-stdin'
                    bat 'docker push sharanya0705/new_myapp:v1'
                }
            }
        }
    }
}