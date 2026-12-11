
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        PROJECT_DIR = 'HealingHub'
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm

                echo 'Repository checkout successful'
                sh 'git rev-parse HEAD'
            }
        }

        stage('Verify Environment') {
            steps {
                dir("${PROJECT_DIR}") {
                    sh 'node --version'
                    sh 'npm --version'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                dir("${PROJECT_DIR}") {
                    sh 'npm ci'
                }
            }
        }
    }
}
