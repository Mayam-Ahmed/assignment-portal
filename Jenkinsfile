pipeline {
    agent any
    options { disableConcurrentBuilds() }
    environment { IMAGE_TAG = "${env.BUILD_NUMBER}" }

    stages {
        stage('Docker Versions') {
            steps {
                sh 'docker version'
                sh 'docker compose version'
                sh 'rm -rf results && mkdir -p results'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t assignment-portal:$IMAGE_TAG .'
            }
        }
        stage('Test with Docker') {
            steps {
                sh 'docker run --name test-docker-$BUILD_NUMBER assignment-portal:$IMAGE_TAG python -m pytest -v --junitxml=/tmp/results.xml'
            }
            post {
                always {
                    sh 'docker cp test-docker-$BUILD_NUMBER:/tmp/results.xml results/docker.xml || true'
                    sh 'docker rm -f test-docker-$BUILD_NUMBER || true'
                }
            }
        }
        stage('Test with Compose') {
            steps {
                sh 'docker compose run --name test-compose-$BUILD_NUMBER test python -m pytest -v --junitxml=/tmp/results.xml'
            }
            post {
                always {
                    sh 'docker cp test-compose-$BUILD_NUMBER:/tmp/results.xml results/compose.xml || true'
                    sh 'docker rm -f test-compose-$BUILD_NUMBER || true'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose up -d --no-build portal'
                sh 'docker compose ps'
            }
        }
    }

    post {
        always {
            junit testResults: 'results/*.xml', allowEmptyResults: true
        }
    }
}
