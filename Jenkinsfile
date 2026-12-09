pipeline {
    agent { label 'node1' }

    stages {
        stage('Checkout') {
            steps {
                echo 'Stage 1: Source code pulled from GitLab onto node1!'
                sh 'ls -la'
            }
        }
        stage('Build & Package') {
            steps {
                echo 'Stage 2: Building JAR with Maven...'
                sh 'mvn clean package'
            }
        }
        stage('Verify JAR') {
            steps {
                echo 'Stage 3: Verifying generated artifact...'
                sh 'ls -lh target/*.jar'
            }
        }
    }
}
