
@Library('ci-library@main') _

pipeline {

    agent any

    environment {
        APP_NAME = 'python-app'
        IMAGE = 'haroonf8/python-app'
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    buildApp(
                        appName: APP_NAME,
                        buildCommand: '''
                            python3 -m venv .venv
                            .venv/bin/pip install -r requirements.txt
                        '''
                    )
                }
            }
        }

        stage('Unit Tests') {
            steps {
                script {
                    runTests(
                        appName: APP_NAME,
                        testCommand: '.venv/bin/python -m pytest -v'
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
                        hostPort: '8082',
                        containerPort: '5000'
                    )
                }
            }
        }
    }
}
