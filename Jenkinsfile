pipeline {
    agent any

    stages {
        stage('Preparation') {
            steps {
                echo 'Stopping and removing old containers...'
                sh '''
                docker stop todorunning || true
                docker rm todorunning || true
                '''
            }
        }

        stage('Build & Run') {
            steps {
                echo 'Building Docker image and running container...'
                dir('app') {
                    sh 'docker build -t todoapp .'
                    sh 'docker run -d -p 3000:3000 --name todorunning todoapp'
                }
            }
        }

        stage('Simple Test') {
            steps {
                echo 'Testing if container is running...'
                sh '''
                if [ "$(docker ps -q -f name=todorunning)" = "" ]; then
                  echo "Container not running!"
                  exit 1
                fi
                echo "Container is running!"
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application successfully deployed!'
            }
        }
    }
}
