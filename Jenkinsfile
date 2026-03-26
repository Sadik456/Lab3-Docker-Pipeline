pipeline {
    agent any
    tools {
        maven "MAVEN3"
    }
    environment {
        DOCKERHUB_PWD = credentials('CredentialID_DockerHubPWD')
    }
    stages {
        stage("Check out") {
            steps {
                git branch: 'main', url: 'https://github.com/Sadik456/Lab3-Docker-Pipeline'
            }
        }
        stage("Build maven project") {
            steps {
                sh 'mvn clean install'
            }
        }
        stage("Docker build") {
            steps {
                script {
                    sh 'docker build -t sadik456/comp367-lab3:1.0 .'
                }
            }
        }
        stage("Docker login") {
            steps {
                script {
                    sh 'docker login -u sadik456 -p ${DOCKERHUB_PWD}'
                }
            }
        }
        stage("Docker push") {
            steps {
                script {
                    sh 'docker push sadik456/comp367-lab3:1.0'
                }
            }
        }
    }
}