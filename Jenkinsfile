pipeline {
    agent {
        docker {
            image 'node:18-alpine'
        }
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build/Test') {
            steps {
                sh 'echo "===== Kiem tra moi truong trong container ====="'
                sh 'node -v'
                sh 'npm -v'
                sh 'npm install'
                sh 'npm test'
            }
        }
    }

    post {
        success {
            echo 'Build/Test thanh cong! Container da duoc Jenkins tu dong huy.'
        }
        failure {
            echo 'Build/Test that bai.'
        }
    }
}
