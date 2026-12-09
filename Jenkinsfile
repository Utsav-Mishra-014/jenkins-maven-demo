pipeline {
    agent { label 'node1' }

    stages {
        stage('Checkout') {
            steps {
                echo 'Stage 1: Source code pulled from GitHub onto node1!'
                sh 'ls -la'
            }
        }
        stage('Build & Package') {
            steps {
                echo 'Stage 2: Building JAR with Maven...'
                sh 'mvn clean package'
            }
        }
        stage('Docker Build') {
            steps {
                echo 'Stage 3: Building Docker Image using sh step...'
                sh 'docker build -t my-java-app:${BUILD_NUMBER} .'
                sh 'docker images | grep my-java-app'
            }
        }
    }
}
