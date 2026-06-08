pipeline {
    agent any

    environment {
        IMAGE_NAME = "sambo14/demo"
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
            }
        }

        stage('Deploy DEV') {
            when {
                branch 'dev'
            }

            steps {
                echo 'Deploying to DEV'
            }
        }

        stage('Approval') {
            when {
                branch 'main'
            }

            steps {
                input 'Deploy to Production?'
            }
        }

        stage('Deploy PROD') {
            when {
                branch 'main'
            }

            steps {
                echo 'Deploying to PROD'
            }
        }
    }
}