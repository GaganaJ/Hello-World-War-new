pipeline {
    agent any
    tools {
        dockerTool 'docker-tool'
    }
    environment {
        DOCKER_HOST = 'tcp://172.17.0.1:2375'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t gaganaj/mvn_docker:${BUILD_NUMBER} ."
            }
        }
        stage('Push Docker Image') {
            steps {
                withDockerRegistry(credentialsId: 'docker-hub-creds', url: '') {
                    sh "docker push gaganaj/mvn_docker:${BUILD_NUMBER}"
                }
            }
        }
        stage('Deploy Step') {
            steps {
                sh "docker rm -f tom_docker || true"
                sh "docker run -d -p 8070:8080 --name tom_docker gaganaj/mvn_docker:${BUILD_NUMBER}"
            }
        }
    }
}

