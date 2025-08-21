pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh'''
                    echo "Building docker image..."
                    docker build -t user-service:v1 .
                    docker tag user-service:v1 rasheed1800/jenkins-user-service:v$BUILD_NUMBER
                '''
            }
        }

        stage('Push') {
            steps {
                sh'''
                    echo "Pushing docker image to dockerhub..."
                    docker push rasheed1800/jenkins-user-service:v$BUILD_NUMBER
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh'''
                    echo "Deploying into swarm..."
                    ssh ubuntu@100.26.202.106 docker service update --image rasheed1800/jenkins-user-service:v$BUILD_NUMBER ffm_user
                '''
            }
        }
    }
}




