pipeline {
    environment {
        DOCKER_ID = "ton_dockerhub_id"
        DOCKER_IMAGE = "datascientestapi"
        DOCKER_TAG = "v.${BUILD_ID}.0"
    }
    agent any
    stages {
        stage('Docker Build') {
            steps {
                sh '''
                  docker build -t $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG .
                '''
            }
        }
        stage('Docker Run') {
            steps {
                sh '''
                  docker run -d -p 80:80 --name jenkins $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
                  sleep 5
                '''
            }
        }
        stage('Test') {
            steps {
                sh 'curl localhost'
            }
        }
        stage('Docker Push') {
            environment {
                DOCKER_PASS = credentials("DOCKER_HUB_PASS")
            }
            steps {
                sh '''
                  docker login -u $DOCKER_ID -p $DOCKER_PASS
                  docker push $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
                '''
            }
        }
        stage('Deploy Dev') {
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                sh '''
                  mkdir -p .kube
                  cat $KUBECONFIG > .kube/config
                  sed -i "s+tag.*+tag: ${DOCKER_TAG}+g" fastapi/values.yaml
                  helm upgrade --install app fastapi --namespace dev
                '''
            }
        }
        stage('Deploy Prod') {
            input {
                message "Déployer en production ?"
                ok "Oui"
            }
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                sh '''
                  mkdir -p .kube
                  cat $KUBECONFIG > .kube/config
                  helm upgrade --install app fastapi --namespace prod
                '''
            }
        }
    }
    post {
        success { echo 'Pipeline terminé avec succès ✅' }
        failure { echo 'Erreur lors du pipeline ❌' }
    }
}

