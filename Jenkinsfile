pipeline {

    agent any

    tools {
        maven 'maven3'
    }
    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out EventSpot source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building EventSpot backend'

                sh 'mvn -B -f backend/pom.xml clean package -DskipTests'
            }
        }

        stage('Post Build') {
            steps {
                echo 'Build process completed'
            }
        }
    }

    post {
        success {
            echo 'EventSpot build successful!'
        }

        failure {
            echo 'EventSpot build failed!'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
