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
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker tag assignment-portal:$IMAGE_TAG $DH_USER/assignment-portal:$GIT_COMMIT'
                    sh 'docker push $DH_USER/assignment-portal:$GIT_COMMIT'
                }
            }
            post {
                always { sh 'docker logout' }
            }
        }
        stage('Health Check') {
            steps {
                sh 'docker compose up -d --no-build --wait --wait-timeout 90 portal'
                sh 'docker compose ps'
                sh 'curl -fsS -o /dev/null -w "HTTP status %{http_code}" http://host.docker.internal:5000/'
            }
        }
    
    post {
        always {
            junit testResults: 'results/*.xml', allowEmptyResults: true
        }
    }
}
