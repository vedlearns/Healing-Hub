
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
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

                sh 'echo "Current commit:"'
                sh 'git rev-parse HEAD'

                sh 'echo "Repository structure:"'
                sh 'ls -la'
            }
        }

        stage('Verify Environment') {
            steps {
                dir("${PROJECT_DIR}") {
                    echo 'Checking Node.js environment'

                    sh 'node --version'
                    sh 'npm --version'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                dir("${PROJECT_DIR}") {
                    echo 'Installing project dependencies'

                    sh 'npm ci'
                }
            }
        }

        stage('Production Build') {
            steps {
                dir("${PROJECT_DIR}") {
                    echo 'Generating production build'

                    sh 'npm run build'
                }
            }
        }

        stage('Validate Build Output') {
            steps {
                dir("${PROJECT_DIR}") {
                    echo 'Validating generated build files'

                    sh 'test -f dist/index.html'
                    sh 'echo "Build files:"'
                    sh 'find dist -maxdepth 2 -type f'
                    sh 'du -sh dist'
                }
            }
        }

        stage('Archive Build Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'HealingHub/dist/**',
                    fingerprint: true
                )

                echo 'Build artifacts archived successfully'
            }
        }
    }

    post {
        success {
            echo 'CI PIPELINE COMPLETED SUCCESSFULLY'
        }

        failure {
            echo 'CI PIPELINE FAILED - CHECK CONSOLE OUTPUT'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
