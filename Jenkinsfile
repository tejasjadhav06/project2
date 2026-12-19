pipeline{
    agent any
    
    stages{
        stage("Get Code"){
            steps{
                git branch:"main",url:"https://github.com/tejasjadhav06/project2.git"
            }
        }
        stage("Build Docker Image"){
            steps{
                sh "docker build -t tejas0227/project2:${BUILD_NUMBER} ."
            }
        }
        stage('Login to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                        sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin"
                    }
                } 
            }   
        }    
        stage("Push Image to Docker Hub"){
            steps{
                sh "docker push tejas0227/project2:${BUILD_NUMBER}"
            }
        }
        stage("Update Deployment Image"){
            steps{
                sh "kubectl set image deployment proj2 project2=tejas0227/project2:${BUILD_NUMBER}"
            }
        }
    }
}
