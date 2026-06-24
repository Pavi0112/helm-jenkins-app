pipeline {
    agent any

    stages {
        stage('Verify Tools') {
            steps {
                sh 'kubectl get nodes'
                sh 'helm version'
            }
        }

        stage('Deploy with Helm') {
            steps {
                sh '''
                  helm upgrade --install myapp-helm ./myapp \
                    --namespace helm-demo \
                    --create-namespace
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                  kubectl get pods -n helm-demo
                  kubectl get svc -n helm-demo
                  helm list -n helm-demo
                '''
            }
        }
    }
}
