pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git branch: 'dev',
                    url: 'https://github.com/Hadi1-Design/devops-app.git'
            }
        }
        stage('Build') {
            steps {
                sh 'sudo docker compose build'
            }
        }
        stage('Run') {
            steps {
                sh 'sudo docker compose up -d'
            }
        }
    }
}
