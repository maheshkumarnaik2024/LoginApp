pipeline {
    agent any

    stages {

        stage('Environment') {
            steps {
                sh '''
                    whoami
                    pwd
                    echo "PATH=$PATH"
                    which dotnet || true
                    dotnet --version || true
                '''
            }
        }
    }
}