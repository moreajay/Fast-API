pipeline {
   agent any

   stages {

      stage('Clone repo') {
        steps {
          git branch: 'main',
             url: 'https://github.com/moreajay/FastAPI.git'
           }
       }

       stage('Stop existing containers') {
        steps {
             sh 'docker compose down || true'
           }
       }

       stage('Stop existing containers') {
        steps {
             sh 'docker compose down || true'
           }
       }

      stage('Build and Deploy') {
        steps {
              
              sh 'docker compose up -d --build'
           }
       }
     
     stage('Check Running Containers') {
        steps {
           sh 'docker ps'
             }
       }

     } 
      
      post {
          success {
              echo "Deployment completed"
              }
          failure {
              echo "Deployment failed"
             }
       }
  }