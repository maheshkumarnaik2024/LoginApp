pipeline {
    agent any

    environment {
        DOTNET_ROOT = '/usr/share/dotnet'
        PATH = "/usr/share/dotnet:${env.PATH}"
    }

    stages {
        stage('Restore') {
            steps {
                sh 'dotnet --version'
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
                sh 'dotnet publish -c Release -o publish'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t loginapp:v1 .'
            }
        }
    }
}