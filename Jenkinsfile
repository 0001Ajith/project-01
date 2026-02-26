pipeline {
      agent any

      environment {
          DOCKER_CREDS     = credentials('docker-creds')
          KUBERCONFIG_DATA = credentials('k3s-creds')
          IMAGE_NAME       = "001ajith/project1"
      }

      stages {

        stages('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/0001Ajith/project-01'
            } 
        }
  }
}


