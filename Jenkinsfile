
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

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'ec2-ssh-key',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        apt-get update
                        apt-get install -y openssh-client

                        ssh -o StrictHostKeyChecking=accept-new \
                            -i "$SSH_KEY" \
                            "$SSH_USER@3.25.168.134" \
                            'set -e
                             cd ~/ShopSphere
                             git pull origin main
                             sudo docker build -t shopsphere .
                             sudo docker rm -f shopsphere-ec2 || true
                             sudo docker run -d --name shopsphere-ec2 -p 80:80 shopsphere'
                    '''
                }
            }
        }
    }
}
