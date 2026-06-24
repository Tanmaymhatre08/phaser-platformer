pipeline {
    agent any

    environment {
        REGISTRY = "docker.io/yourusername"
        IMAGE_NAME = "aether-dash-platformer"
        IMAGE_TAG = "${BUILD_NUMBER}"
        KUBECONFIG_CREDENTIAL_ID = "k3s-kubeconfig"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Test Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    echo "Building Docker Image: ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} ."
                    sh "docker tag ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Push Docker Image') {
            // Note: Configure docker credentials in Jenkins for actual registry pushing
            steps {
                script {
                    echo "Skipping push to remote registry in template mode. Update Jenkins credentials to enable."
                    // withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    //     sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                    //     sh "docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                    //     sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                    // }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    echo "Deploying to Kubernetes K3s on AWS EC2..."
                    // In real environment, write kubeconfig, set context and run kubectl:
                    // withCredentials([file(credentialsId: "${KUBECONFIG_CREDENTIAL_ID}", variable: 'KUBECONFIG')]) {
                    //     sh "kubectl --kubeconfig=\$KUBECONFIG apply -f k8s/deployment.yaml"
                    //     sh "kubectl --kubeconfig=\$KUBECONFIG apply -f k8s/ingress.yaml"
                    //     sh "kubectl --kubeconfig=\$KUBECONFIG set image deployment/aether-dash-platformer aether-dash-platformer=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                    //     sh "kubectl --kubeconfig=\$KUBECONFIG rollout status deployment/aether-dash-platformer"
                    // }
                    
                    // Local execution fallback if running directly on EC2 instance:
                    sh "kubectl apply -f k8s/deployment.yaml"
                    sh "kubectl apply -f k8s/ingress.yaml"
                    sh "kubectl rollout restart deployment/aether-dash-platformer"
                }
            }
        }
    }

    post {
        success {
            echo "CI/CD Pipeline finished successfully! Game is running on AWS EC2 Kubernetes cluster."
        }
        failure {
            echo "Pipeline failed. Check build logs."
        }
    }
}
