pipeline {
        agent any
        stages {
                stage("Fetch code") {
                        steps {
                                git branch: 'main', url:'https://github.com/cdacprep6-star/project2.git'
                        }
                }
                stage("Build Docker Image") {
                        steps {
                                sh "docker build -t cdac2103/project2:${BUILD_NUMBER} ."
                        }
                }
                stage("Login to Docker hub") {
                        steps {
                                script {
                                        withCredentials([string(credentialsId: 'docker-pat', variable: 'DOCKER_PAT')]) {
                                                sh 'echo "$DOCKER_PAT" | docker login -u cdac2103 --password-stdin'
                                        }
                                }
                        }
                }
                stage("Push image to Docker hub") {
                        steps {
                                sh "docker push cdac2103/project2:${BUILD_NUMBER}"
                        }
                }
                stage("Update image to minikube") {
                        steps {
                                sh "kubectl set image deployment proj2 project2=cdac2103/project2:${BUILD_NUMBER}"
                        }
                }
        }
}
