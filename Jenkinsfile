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

     stage('checkout'){
       steps{
        checkout scm 
       }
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

      stage('Deploy MongoDB'){

        steps{
          script {

            withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'kube_config', namespace: '', restrictKubeConfigAccess: false, serverUrl: 'https://172.16.144.24:6443') {
               
                sh ''' 
                  
                  kubectl apply -f mongo.yaml -n full
                  sleep 10
                  kubectl get all -n full
                  '''
         }

          }
              
        }


      }
      
      stage('Deploy Backend'){


         steps{
            script{

           withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'kube_config', namespace: '', restrictKubeConfigAccess: false, serverUrl: 'https://172.16.144.24:6443') {
              
                dir('employees-back-mongo'){

                sh ''' 
                 ls -la 
                  sed -i "s|{{BACKEND_IMAGE}}|$BACKEND_IMAGE|g" deploy_back.yaml

                  kubectl apply -f deploy_back.yaml -n full
                  sleep 10
                  kubectl get all -n full
                  '''
         }
               }
               }
            }
         }

        stage('Deploy Frontend'){


         steps{
            script{
              
            withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'kube_config', namespace: '', restrictKubeConfigAccess: false, serverUrl: 'https://172.16.144.24:6443') {
                
                dir('employees-front-mongo'){

                sh ''' 
                  sed -i "s|{{FRONTEND_IMAGE}}|$FRONTEND_IMAGE|g" deploy_front.yaml

                  kubectl apply -f deploy_front.yaml -n full
                  sleep 10
                  kubectl get all -n full
                  '''
         }
               }
               }
            }
         }

        
        stage('Deploy Ingress'){


         steps{
            script{
              
               withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'kube_config', namespace: '', restrictKubeConfigAccess: false, serverUrl: 'https://172.16.144.24:6443') {
               
                sh ''' 
                  
                  kubectl apply -f ingress.yaml -n full
                  sleep 10
                  kubectl get ingress -n full
                  '''
               }
               }
               }
       }
         


       
       

       
       




      }





  }



