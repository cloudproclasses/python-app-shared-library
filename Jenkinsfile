@Library('ci-library@main') _

pipeline {

    agent any

    environment {
        APP_NAME = 'python-app'
        IMAGE = 'yourusername/python-app'
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Build') {
            steps {
                script {
                    buildApp(
                        appName: APP_NAME,
                        buildCommand: 'pip install -r requirements.txt'
                    )
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    runTests(
                        appName: APP_NAME,
                        testCommand: 'pytest'
                    )
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    buildImage(
                        image: IMAGE,
                        tag: TAG
                    )
                }
            }
        }

        stage('Push') {
            steps {
                script {
                    pushImage(
                        image: IMAGE,
                        tag: TAG,
                        registry: 'https://index.docker.io/v1/',
                        credentialsId: 'dockerhub-creds'
                    )
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    deployApp(
                        appName: APP_NAME,
                        image: IMAGE,
                        tag: TAG,
                        hostPort: '8081',
                        containerPort: '5000'
                    )
                }
            }
        }
    }
}
