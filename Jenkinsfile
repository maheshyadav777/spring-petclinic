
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
                sh 'aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws'
                sh 'docker push public.ecr.aws/x8k3q0w9/petclinicnew:latest'
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster
                    kubectl apply -f eks-deploy-k8s.yaml
                '''
            }
        }
    }
}
