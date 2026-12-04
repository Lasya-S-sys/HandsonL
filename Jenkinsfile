pipeline {

    agent any

    environment {
        IMAGE_NAME = "node-web-app"
        CLUSTER_NAME = "kind"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Load Image into Kind') {
            steps {
                echo 'Loading Docker image into Kubernetes cluster'

                sh '''
                    kind load docker-image ${IMAGE_NAME}:${BUILD_NUMBER} --name ${CLUSTER_NAME}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Kubernetes'

                sh '''
                    sed "s/__IMAGE_TAG__/${BUILD_NUMBER}/g" \
                    k8s-manifests/deployment.yaml | kubectl apply -f -

                    kubectl apply -f k8s-manifests/service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Kubernetes deployment'

                sh '''
                    kubectl rollout status deployment/node-deployment --timeout=180s

                    kubectl get deployments
                    kubectl get pods
                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
