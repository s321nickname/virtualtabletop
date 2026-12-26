pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        PATH = "${env.PATH}:/snap/bin:/usr/local/bin"
        TAG  = "pipe-${env.BUILD_NUMBER}"
    }

    stages {
        stage('Construir imagen') {
            steps {
                sh 'echo "Build lanzado desde el jenkinsfile en el Git" && docker build -t vtt:$TAG .'
            }
        }
        stage('Docker') {
            steps {
                sh '''
                    docker rm -f vtt 2>/dev/null || true
                    docker run -d -p 8272:8272 --name vtt vtt:$TAG
                '''
            }
        }
        stage('Kubernetes') {
            steps {
                sh '''
                    minikube image load vtt:$TAG
                    sed -i "s#image: vtt:latest#image: vtt:$TAG#" k8s/deployment.yaml
                    kubectl apply -f k8s/
                    kubectl rollout status deployment/vtt --timeout=180s
                    kubectl get pods
                '''
            }
        }
    }
}
