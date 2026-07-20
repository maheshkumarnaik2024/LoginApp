pipiline{
    agent any
    stage('Connect to AKS') {
    steps {
        sh '''
        az aks get-credentials \
          --resource-group mahesh \
          --name akstest \
          --overwrite-existing

        echo "===== Current Context ====="
        kubectl config current-context

        echo "===== Namespaces ====="
        kubectl get ns

        echo "===== Deployments ====="
        kubectl get deployment -A

        echo "===== Pods ====="
        kubectl get pods -A
        '''
    }
}
}