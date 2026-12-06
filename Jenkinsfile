pipeline {

    agent any

    tools {
        maven 'maven3'
    }

    stages {

        // ================= CI PART =================

        stage('Checkout') {
            steps {
                echo 'EventSpot source code checked out'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building EventSpot backend'
                sh 'mvn -B -f backend/pom.xml clean verify'
            }
            post {
                always {
                    junit 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar',
                fingerprint: true
            }
        }

        // ================= CD PART =================

        stage('Docker Build') {
            when { branch 'main' }
            steps {
                echo 'Building Backend and Frontend Docker images...'
                sh "IMAGE_TAG=${BUILD_NUMBER} docker compose build"
            }
        }

        stage('Push to Docker Hub') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh "IMAGE_TAG=${BUILD_NUMBER} docker compose push"
                    sh 'docker logout'
                }
            }
        }

        stage('Deploy') {
            when { branch 'main' }
            steps {
                echo 'Deploying EventSpot with Docker Compose...'
                sh "IMAGE_TAG=${BUILD_NUMBER} docker compose up -d"
            }
        }
    }

    post {
        success {
            echo 'EventSpot CI/CD completed successfully!'
        }

        failure {
            echo 'EventSpot CI/CD failed!'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
