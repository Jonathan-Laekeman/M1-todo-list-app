pipeline {
    agent any

    stages {
        stage('Preparation') {
            steps {
                echo 'Cleaning up old containers...'
                script {
                    // Failsafe cleanup
                    sh 'docker stop todorunning || true'
                    sh 'docker rm todorunning || true'
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                dir('app') {
                    sh 'docker build -t todoapp .'
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Running container for tests...'
                script {
                    sh 'docker run -d --name todorunning -p 3000:3000 todoapp'

                    sh 'sleep 5'

                    sh 'docker exec todorunning curl -f http://localhost:3000'

                    sh 'docker stop todorunning'
                    sh 'docker rm todorunning'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application successfully deployed!'
            }
        }
    }
}
