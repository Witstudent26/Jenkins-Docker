pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          docker.build("yourdockerhubusername/myapp:${BUILD_ID}")
        }
      }
    }

    stage('Run Container') {
      steps {
        sh 'docker run -d -p 8080:3000 yourdockerhubusername/myapp:${BUILD_ID}'
      }
    }
  }
}
