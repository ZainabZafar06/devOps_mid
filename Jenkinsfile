pipeline {
    agent any

    triggers {
        githubPush()
    }
    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Check Docker') {
            steps {
                bat 'docker version'
                bat 'docker compose version'
                bat 'if exist reports rmdir /s /q reports'
                bat 'mkdir reports'
            }
        }

        stage('Build') {
            steps {
                bat 'docker build -t portal:%IMAGE_TAG% .'
            }
        }

        stage('Test with Docker') {
            steps {
                bat 'docker run --name test-docker-%BUILD_NUMBER% portal:%IMAGE_TAG% python -m pytest -v --junitxml=/tmp/junit.xml'
            }
            post {
                always {
                    bat returnStatus: true, script: 'docker cp test-docker-%BUILD_NUMBER%:/tmp/junit.xml reports/docker.xml'
                    bat returnStatus: true, script: 'docker rm -f test-docker-%BUILD_NUMBER%'
                }
            }
        }

        stage('Test with Compose') {
            steps {
                bat 'docker compose run -T --name test-compose-%BUILD_NUMBER% test python -m pytest -v --junitxml=/tmp/junit.xml'
            }
            post {
                always {
                    bat returnStatus: true, script: 'docker cp test-compose-%BUILD_NUMBER%:/tmp/junit.xml reports/compose.xml'
                    bat returnStatus: true, script: 'docker rm -f test-compose-%BUILD_NUMBER%'
                }
            }
        }
        stage('Deploy') {
            steps {
                bat 'docker compose up -d --no-build portal'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    bat '@echo %DH_TOKEN%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker tag portal:%IMAGE_TAG% %DH_USER%/portal:%GIT_COMMIT%'
                    bat 'docker push %DH_USER%/portal:%GIT_COMMIT%'
                }
            }
            post {
                always {
                    bat returnStatus: true, script: 'docker logout'
                }
            }
        }

        stage('Health Check') {
            steps {
                bat 'docker compose up -d --no-build --wait --wait-timeout 60 portal'
                bat 'curl -f http://localhost:5000/'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/*.xml'
        }
    }
}