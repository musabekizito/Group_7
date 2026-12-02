
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'assignment-website'
        CONTAINER_NAME = 'assignment-website'
        APP_PORT = '8081'
    }

    stages {

        stage('1. Checkout Source Code') {
            steps {
                echo 'Downloading source code...'
                checkout scm
            }
        }

        stage('2. Build Docker Image') {
            steps {
                echo 'Building website Docker image...'
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('3. Test Docker Image') {
            steps {
                echo 'Testing Docker image...'
                sh '''
                    docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} \
                      test -s /usr/share/nginx/html/index.html

                    docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} \
                      nginx -t
                '''
            }
        }

        stage('4. Deploy Application') {
            steps {
                echo 'Deploying website...'
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${APP_PORT}:80 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('5. Verify Deployment') {
            steps {
                echo 'Checking deployment...'
                sh '''
                    docker ps --filter "name=${CONTAINER_NAME}"
                    docker exec ${CONTAINER_NAME} \
                      test -s /usr/share/nginx/html/index.html
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed successfully!'
            echo 'Website URL: http://localhost:8081'
        }

        failure {
            echo 'ERROR: Deployment failed. Check Jenkins Console Output.'
        }
    }
}
