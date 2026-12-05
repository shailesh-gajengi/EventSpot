pipeline {

    agent any

    tools {
        maven 'maven3'
    }
 
    stages {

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
    }

    post {
        success {
            echo 'EventSpot CI completed successfully!'
        }

        failure {
            echo 'EventSpot CI failed!'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
