pipeline {
    agent any

    stages {
        stage('Preparation') {
            steps {
                echo 'Cleaning up old containers...'
                script {
                    sh 'docker stop todorunning || true'
                    sh 'docker rm todorunning || true'
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                dir('app') {   // omdat de Dockerfile in de app/ map staat
                    sh 'docker build -t todoapp .'
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Running container for tests...'
                sh 'docker run -d -p 3000:3000 --name todorunning todoapp'
                sh 'sleep 5' // even wachten tot hij draait
                sh 'curl -f http://localhost:3000 || exit 1'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Todo List App successfully deployed!'
            }
        }
    }
}
