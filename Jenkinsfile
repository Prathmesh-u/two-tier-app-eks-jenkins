pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO  = '123456789012.dkr.ecr.ap-south-1.amazonaws.com/fresher-mng'
        APP_NAME  = 'fresher-mng'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                  docker build -t ${APP_NAME}:latest .
                """
            }
        }

        stage('Login to ECR & Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-creds',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh """
                      export AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
                      export AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
                      export AWS_DEFAULT_REGION=${AWS_REGION}

                      aws ecr get-login-password --region ${AWS_REGION} | \
                        docker login --username AWS --password-stdin ${ECR_REPO}

                      IMAGE_TAG=${BUILD_NUMBER}
                      docker tag ${APP_NAME}:latest ${ECR_REPO}:\${IMAGE_TAG}
                      docker push ${ECR_REPO}:\${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-creds',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh """
                      export AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
                      export AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
                      export AWS_DEFAULT_REGION=${AWS_REGION}

                      # Ensure kubeconfig is set up to talk to your EKS cluster
                      # Example (once per agent, or do manually):
                      # aws eks update-kubeconfig --name fresher-mng-cluster --region ${AWS_REGION}

                      IMAGE_TAG=${BUILD_NUMBER}
                      NEW_IMAGE=${ECR_REPO}:\${IMAGE_TAG}

                      # Substitute image placeholder and apply manifests
                      sed "s#IMAGE_PLACEHOLDER#\${NEW_IMAGE}#g" k8s/deployment.yaml | kubectl apply -f -
                      kubectl apply -f k8s/service.yaml
                    """
                }
            }
        }
    }
}
