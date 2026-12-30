pipeline {

    agent any

    environment {
        registry = "public.ecr.aws/x8k3q0w9/petclinicnew"
    }

    stages {

        stage('Cloning Git') {
            steps {
                git branch: 'main',
                url: 'https://github.com/maheshyadav777/spring-petclinic.git'
            }
        }

        stage('Build') {
            steps {
                sh './mvnw clean package -Dmaven.test.skip=true'
            }
        }

        stage('Building image') {
            steps {
                sh 'docker build -t petclinicnew .'
                sh 'docker tag petclinicnew:latest public.ecr.aws/x8k3q0w9/petclinicnew:latest'
            }
        }

        stage('Pushing to ECR') {
            steps {
                sh 'aws ecr-public get-login-password --region us-east-1 |docker login --username AWS --password-stdin public.ecr.aws'
                sh 'docker push public.ecr.aws/x8k3q0w9/petclinicnew:latest'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker stop petclinic || true'
                sh 'docker rm petclinic || true'
                sh 'docker run -d -p 8081:8080 --name petclinic petclinicnew'
            }
        }
    }
}
