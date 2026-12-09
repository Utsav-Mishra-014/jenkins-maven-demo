pipeline {
    agent { label 'node1' }

    environment {
        DOCKER_IMAGE = "utsavmishra882004/my-java-app"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Stage 1: Source code pulled from GitHub onto node1!'
            }
        }
        stage('Build & Package') {
            steps {
                echo 'Stage 2: Building JAR with Maven...'
                sh 'mvn clean package'
            }
        }
        stage('Docker Build & Push') {
            steps {
                echo 'Stage 3: Building and Pushing Docker Image to Docker Hub...'
                sh "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} ."
                sh "docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}"
            }
        }
    }
}
