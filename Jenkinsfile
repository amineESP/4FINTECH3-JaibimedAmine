pipeline {
  agent any
  environment {
    DOCKER_USER = 'aminejaibi'
    PREFIXE     = 'jaibimedamine-4fintech3-dev-ops'

    IMAGE_BACK  = "${DOCKER_USER}/${PREFIXE}-back:${BUILD_NUMBER}"
    JAVA_HOME   = '/usr/lib/jvm/java-17-openjdk-amd64'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('MySQL de test') {
      steps { sh 'docker compose up -d --wait mysql' }
    }
    stage('Build et tests') {
      steps { sh 'mvn clean package' }
    }
    stage('SonarQube') {
      steps {
        withSonarQubeEnv('sonar') {
          sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
        }
      }
    }
    stage('Image Docker') {
      steps {
        sh 'docker build -t "$IMAGE_BACK" .'
      }
    }
    stage('Push Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub',
            usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push "$IMAGE_BACK"'
        }
      }
    }
    stage('Deploiement Kubernetes') {
      steps {
        sh 'sed -e "s|IMAGE_BACK|$IMAGE_BACK|" k8s/app.yaml | kubectl apply -f -'
        sh 'kubectl rollout status deployment/backend --timeout=300s'
      }
    }
    stage('Monitoring') {
      steps { sh 'docker compose up -d prometheus grafana' }
    }
  }
  post {
    always { sh 'docker logout' }
  }
}
