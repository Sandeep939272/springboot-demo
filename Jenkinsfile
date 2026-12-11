pipeline{
    agent any
    environment{
        IMAGE_NAME='springboot-demo'
    }
    stages{
        stage('build java application '){
            steps{
                bat 'mvnw.cmd clean package'
            }
        }
        stage('build image'){
            steps{
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }
        stage('deploy'){
            steps{
                bat'''
                docker stop springboot-demo 2>NUL || echo container not running
                docker rm springboot-demo 2>NUL || echo container does not exist
                docker run -d --name springboot-demo -p 8081:8080 %IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }

    }
}