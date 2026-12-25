pipeline {

    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '542743204323'
        ECR_REPOSITORY = 'sample-eks'
        IMAGE_TAG = "${BUILD_NUMBER}"
        ECR_REGISTRY = '542743204323.dkr.ecr.ap-south-1.amazonaws.com'
    }

    stages {

        stage('Verify Agent') {
            steps {
                sh '''
                    hostname
                    whoami
                    java -version
                    docker --version
                    aws --version
                '''
            }
        }

        stage('Check Execution Environment') {
    steps {
        sh '''
            echo "Hostname:"
            hostname

            echo "User:"
            whoami

            echo "Groups:"
            id

            echo "Docker socket:"
            ls -l /var/run/docker.sock

            echo "AWS identity:"
            aws sts get-caller-identity
        '''
    }
}

        stage('AWS Authentication') {
            steps {
                sh '''
                    aws sts get-caller-identity
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $ECR_REPOSITORY:$IMAGE_TAG .
                '''
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin $ECR_REGISTRY
                '''
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh '''
                    docker tag $ECR_REPOSITORY:$IMAGE_TAG \
                    $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
                '''
            }
        }
    }
}
