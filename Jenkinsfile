pipeline {
  agent any

  environment {
    DOCKERHUB_CRED = credentials('dockerhub-creds')
    IMAGE_BACKEND = "yourdockerhubusername/blog-backend"
    IMAGE_FRONTEND = "yourdockerhubusername/blog-frontend"
    EC2_HOST = "ec2-user@your-ec2-ip"
    GIT_REPO = "https://github.com/yourusername/ci-cd-blog-devops-project.git"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM', branches: [[name: '*/main']], userRemoteConfigs: [[url: "${GIT_REPO}"]]])
      }
    }

    stage('Build Backend') {
      steps {
        dir('server') {
          sh 'npm install'
        }
      }
    }

    stage('Prepare Frontend') {
      steps {
        dir('client') {
          sh 'mkdir -p build'
          sh 'cp -r public/* build/ || true'
        }
      }
    }

    stage('Docker Build') {
      steps {
        sh "docker build -t ${IMAGE_BACKEND}:latest -f Dockerfile.server server"
        sh "docker build -t ${IMAGE_FRONTEND}:latest -f ../Dockerfile.client client"
      }
    }

    stage('Docker Login & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
          sh 'echo $PASS | docker login -u $USER --password-stdin'
          sh "docker push ${IMAGE_BACKEND}:latest || true"
          sh "docker push ${IMAGE_FRONTEND}:latest || true"
        }
      }
    }

    stage('Deploy to EC2') {
      steps {
        sshagent(['ec2-ssh-key']) {
          sh "ssh -o StrictHostKeyChecking=no ${EC2_HOST} 'cd ~/ci-cd-blog-devops-project || git clone ${GIT_REPO} ~/ci-cd-blog-devops-project; cd ~/ci-cd-blog-devops-project; git pull; docker-compose down || true; docker-compose up -d --build'"
        }
      }
    }
  }

  post {
    success {
      echo 'Build and deploy successful'
    }
    failure {
      echo 'Build or deploy failed'
    }
  }
}
