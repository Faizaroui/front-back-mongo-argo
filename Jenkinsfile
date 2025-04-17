pipeline {
  agent any 


    environment {
        DOCKER_ID = 'docker_id'
        KUBECONFIG = 'kube_config'
        BUILD_NUMBER = "${env.BUILD_NUMBER}"
        BACKEND_IMAGE = "houcemdevops/back-full:${env.BUILD_NUMBER}"
        FRONTEND_IMAGE = "houcemdevops/front-full:${env.BUILD_NUMBER}"

    }


  stages {
     stage('checkout')
       steps{
        checkout scm 
       }
     
      stage('Build Image Backend') {

         steps{
            script {
    
            dir('employees-back-mongo') {

                  docker.build("${env.BACKEND_IMAGE}", '-f Dockerfile .')
            }

            }

         }   

      }

   
      stage('Build Image Frontend') {

         steps{
            script {
    
            dir('employees-front-mongo') {

                  docker.build("${env.FRONTEND_IMAGE}", '-f Dockerfile .')
            }

            }

         }   

      }

      stage('Push Images') {

         steps{
            script {
               withDockerRegistry(credentialsId: 'docker_id', url: 'https://index.docker.io/v1/') {
                   docker.image("${env.BACKEND_IMAGE}").push()
                   docker.image("${env.FRONTEND_IMAGE}").push()

            }


         }



      }  
























  }



}