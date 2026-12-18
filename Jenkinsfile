pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Abdulla-engineer/ShopSphere.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building ShopSphere'
                sh 'docker build -t shopsphere .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing ShopSphere'
                sh 'docker images shopsphere'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying ShopSphere'
                sh 'docker stop shopsphere-container || true'
                sh 'docker rm shopsphere-container || true'
                sh 'docker run -d -p 8080:80 --name shopsphere-container shopsphere'
            }
        }
    }
}
