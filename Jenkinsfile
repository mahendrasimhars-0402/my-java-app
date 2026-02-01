pipeline {

    agent any

    environment {
        IMAGE_NAME = "mahendrasimha0403/my-java-app"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub')
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'git@github.com:mahendrasimhars-0402/my-java-app.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:latest")
                }
            }
        }

        stage('Push Image To Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub') {
                        dockerImage.push()
                    }
                }
            }
        }
    }

    post {

        success {
            echo "✅ Maven Java Pipeline Successful"
        }

        failure {
            echo "❌ Pipeline Failed"
        }

        always {
            deleteDir()
        }
    }
}
