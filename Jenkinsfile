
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

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm

                echo 'Repository checkout successful'

                sh 'echo "Current directory:"'
                sh 'pwd'

                sh 'echo "Current commit:"'
                sh 'git rev-parse HEAD'

                sh 'echo "Repository files:"'
                sh 'ls -la'
            }
stage('Verify Environment') {
    steps {
        dir('HealingHub') {
            sh 'node --version'
            sh 'npm --version'
        }
    }
}
        }
    }
}
