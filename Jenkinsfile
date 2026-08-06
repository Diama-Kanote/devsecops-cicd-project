pipeline {
    agent any

    stages {
        stage('Checkout Git') {
            steps {
                echo '=== Récupération du code source depuis GitHub ==='
                git branch: 'main', url: 'https://github.com/Diama-Kanote/devsecops-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '=== Construction de l image Docker ==='
                sh 'docker build -t devsecops-cicd:v1 .'
            }
        }

        stage('Test App') {
            steps {
                echo '=== Test de l application ==='
                sh 'docker run --rm devsecops-cicd:v1 nginx -t'
            }
        }

        stage('Deploy Container') {
            steps {
                echo '=== Déploiement du conteneur Web ==='
                sh 'docker stop devsecops-web || true'
                sh 'docker rm devsecops-web || true'
                sh 'docker run -d --name devsecops-web -p 8081:80 devsecops-cicd:v1'
            }
        }
    }
}
