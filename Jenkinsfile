pipeline {
    agent any

    environment {
        DOCKER_HOST = 'tcp://172.17.0.1:2375'
        IMAGE_NAME = 'gaganaj/mvn_docker'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${gaganaj/mvn_dockerE}:${BUILD_NUMBER} ."
            }
        }

        stage('Push Docker Image') {
            steps {
                withDockerRegistry(credentialsId: 'docker-hub-creds', url: '') {
                    sh "docker push ${gaganaj/mvn_docker}:${BUILD_NUMBER}"
                }
            }
        }

        stage('Deploy Step') {
            steps {
                sh """
                    docker rm -f tom_docker || true
                    docker run -d -p 8070:8080 --name tom_docker ${gaganaj/mvn_docker}:${BUILD_NUMBER}
                """
            }
        }
    }

    post {
        always {
            sh "docker rmi ${gaganaj/mvn_docker}:${BUILD_NUMBER} || true"
        }
    }
}

