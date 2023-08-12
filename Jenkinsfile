pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh'''
                    echo "Building docker image..."
                    docker build -t user-service:v1 .
                    docker tag user-service:v1 shahedmehbub/jenkins-user-service:v$BUILD_NUMBER
                '''
            }
        }

        stage('Push') {
            steps {
                sh'''
                    echo "Pushing docker image to dockerhub..."
                    docker push shahedmehbub/jenkins-user-service:v$BUILD_NUMBER
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh'''
                    echo "Deploying into swarm..."
                    ssh ubuntu@172.31.17.83 docker service update --image shahedmehbub/jenkins-user-service:v$BUILD_NUMBER ffm_user
                '''
            }
        }
    }
}