pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        FRONTEND_IMAGE = "student-management-frontend:${BUILD_NUMBER}"
        BACKEND_IMAGE  = "student-management-backend:${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Frontend - Install, Lint, Test, Build') {
            steps {
                dir('frontend') {
                    script {
                        if (isUnix()) {
                            sh 'npm ci'
                            sh 'npm run lint'
                            sh 'npm test'
                            sh 'npm run build'
                        } else {
                            bat 'npm ci'
                            bat 'npm run lint'
                            bat 'npm test'
                            bat 'npm run build'
                        }
                    }
                }
            }
        }

        stage('Backend - Syntax Validation') {
            steps {
                dir('backend') {
                    script {
                        if (isUnix()) {
                            sh 'python -m compileall -q .'
                        } else {
                            bat 'python -m compileall -q .'
                        }
                    }
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker build -t "$FRONTEND_IMAGE" ./frontend'
                        sh 'docker build -t "$BACKEND_IMAGE" ./backend'
                    } else {
                        bat 'docker build -t "%FRONTEND_IMAGE%" ./frontend'
                        bat 'docker build -t "%BACKEND_IMAGE%" ./backend'
                    }
                }
            }
        }

        stage('Validate Docker Images') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker image inspect "$FRONTEND_IMAGE" >/dev/null'
                        sh 'docker image inspect "$BACKEND_IMAGE" >/dev/null'
                    } else {
                        bat 'docker image inspect "%FRONTEND_IMAGE%"'
                        bat 'docker image inspect "%BACKEND_IMAGE%"'
                    }
                }
            }
        }

        stage('Trivy Vulnerability Scan') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 "$FRONTEND_IMAGE"'
                        sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 "$BACKEND_IMAGE"'
                    } else {
                        bat 'trivy image --severity HIGH,CRITICAL --exit-code 1 "%FRONTEND_IMAGE%"'
                        bat 'trivy image --severity HIGH,CRITICAL --exit-code 1 "%BACKEND_IMAGE%"'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed: frontend checks, backend syntax validation, Docker builds and Trivy scans passed.'
        }
        failure {
            echo 'CI pipeline failed. Review the first failing stage and its console output.'
        }
    }
}
