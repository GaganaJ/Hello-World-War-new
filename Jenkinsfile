pipeline {
   agent any

   environment {
       IMAGE_NAME   = 'gaganaj/mvn_docker'
       REGISTRY_URL = ''
   }

   stages {
      stage('Build Docker Image') {
          steps {
              sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
          }
      }

      stage('Push Docker Image') {
          steps {
              script {
                  docker.withRegistry("${REGISTRY_URL}", 'docker-hub-creds') {
                      sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                  }
              }
          }
      }

      stage('Deploy Step') {
          steps {
              script {
                  docker.withRegistry("${REGISTRY_URL}", 'docker-hub-creds') {
                      sh "docker pull ${IMAGE_NAME}:${BUILD_NUMBER}"
                  }
              }
              sh "docker rm -f tom_docker || true"
              sh "docker run -itd -p 8070:8080 --name tom_docker ${IMAGE_NAME}:${BUILD_NUMBER}"
          }
      }
   }
}
