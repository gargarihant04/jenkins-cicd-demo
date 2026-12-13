pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Stage 1: Checking out source code from branch b1...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Stage 2: Building the project...'
                script {
                    if (isUnix()) {
                        sh 'ls -la'
                    } else {
                        bat 'dir'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Stage 3: Running tests...'
                script {
                    if (isUnix()) {
                        sh 'echo "All tests passed successfully!"'
                    } else {
                        bat 'echo All tests passed successfully!'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Stage 4: Deploying application...'
                script {
                    if (isUnix()) {
                        sh 'echo "Application v2 deployed!"'
                    } else {
                        bat 'echo Application v2 deployed!'
                    }
                }
            }
        }
    }
}
