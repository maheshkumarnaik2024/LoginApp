pipeline {
    agent any

    environment {
        DOTNET_ROOT = '/usr/share/dotnet'
        PATH = "/usr/share/dotnet:${env.PATH}"

        ACR_NAME = "maheshacr"
        IMAGE_NAME = "loginapp"
        IMAGE_TAG = "${BUILD_NUMBER}"

        RESOURCE_GROUP = "mahesh"
        AKS_CLUSTER = "akstest"

        DEPLOYMENT_NAME = "myapp"
        CONTAINER_NAME = "myapp"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Restore') {
            steps {
                sh 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build --configuration Release'
            }
        }

        stage('Publish') {
            steps {
                sh 'dotnet publish --configuration Release -o publish'
            }
        }

        stage('Docker Build') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }
        }

        stage('Azure Login') {
            steps {

                withCredentials([
                    string(credentialsId: 'AZURE_CLIENT_ID', variable: 'CLIENT_ID'),
                    string(credentialsId: 'AZURE_CLIENT_SECRET', variable: 'CLIENT_SECRET'),
                    string(credentialsId: 'AZURE_TENANT_ID', variable: 'TENANT_ID')
                ]) {

                    sh """
                    az login \
                      --service-principal \
                      --username \$CLIENT_ID \
                      --password \$CLIENT_SECRET \
                      --tenant \$TENANT_ID

                    az account show
                    """

                }
            }
        }

        stage('Login to ACR') {
            steps {
                sh """
                az acr login --name ${ACR_NAME}
                """
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh """
                docker tag \
                ${IMAGE_NAME}:${IMAGE_TAG} \
                ${ACR_NAME}.azurecr.io/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Push Image to ACR') {
            steps {
                sh """
                docker push ${ACR_NAME}.azurecr.io/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('Connect to AKS') {
            steps {
                sh """
                az aks get-credentials \
                  --resource-group ${RESOURCE_GROUP} \
                  --name ${AKS_CLUSTER} \
                  --overwrite-existing
                """
            }
        }

        stage('Deploy to AKS') {
            steps {
                sh """
                kubectl set image deployment/${DEPLOYMENT_NAME} \
                ${CONTAINER_NAME}=${ACR_NAME}.azurecr.io/${IMAGE_NAME}:${IMAGE_TAG}

                kubectl rollout status deployment/${DEPLOYMENT_NAME}
                """
            }
        }

        stage('Verification') {
            steps {
                sh """
                kubectl get deployment
                kubectl get pods -o wide
                kubectl get svc
                """
            }
        }
    }

    post {

        success {
            echo 'CI/CD Pipeline Completed Successfully.'
        }

        failure {
            echo 'Pipeline Failed.'
        }
    }
}
