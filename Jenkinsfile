pipeline {
  agent any

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
  }

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'galaxoss/demo-api'
    IMAGE_TAG  = "${env.BUILD_NUMBER}-${sh(script: 'git rev-parse HEAD | cut -c1-7', returnStdout: true).trim()}"
    IMAGE      = "${REGISTRY}/${IMAGE_NAME}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install & Lint') {
      agent {
        docker {
          image 'node:22-alpine'
          reuseNode true
        }
      }
      environment {
        npm_config_cache = "${WORKSPACE}/.npm"
      }
      steps {
        sh 'npm ci'
        sh 'npm run lint'
      }
    }

    stage('Tests') {
      agent {
        docker {
          image 'node:22-alpine'
          reuseNode true
        }
      }
      environment {
        npm_config_cache       = "${WORKSPACE}/.npm"
        JEST_JUNIT_OUTPUT_DIR  = 'reports'
        JEST_JUNIT_OUTPUT_NAME = 'junit.xml'
      }
      steps {
        sh 'npm test -- --reporters=default --reporters=jest-junit'
      }
      post {
        always {
          junit testResults: 'reports/junit.xml'
        }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build -t "$IMAGE:$IMAGE_TAG" .'
      }
    }

    stage('Scan sécurité') {
      steps {
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            aquasec/trivy:0.69.3 image \
            --scanners vuln --severity CRITICAL --exit-code 1 --no-progress \
            "$IMAGE:$IMAGE_TAG"
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DOCKER_USER',
                                          passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login "$REGISTRY" -u "$DOCKER_USER" --password-stdin
            docker push "$IMAGE:$IMAGE_TAG"
            docker tag "$IMAGE:$IMAGE_TAG" "$IMAGE:latest"
            docker push "$IMAGE:latest"
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette || true
          docker run -d --name demo-api-recette --restart unless-stopped \
            -p 3001:3000 -e APP_VERSION="$IMAGE_TAG" "$IMAGE:$IMAGE_TAG"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          for i in 1 2 3 4 5; do
            if docker exec demo-api-recette wget -qO- http://127.0.0.1:3000/health; then
              echo "Smoke test OK (essai $i/5)"; exit 0
            fi
            echo "Essai $i/5 : service pas encore prêt"; sleep 5
          done
          echo "Smoke test KO"; exit 1
        '''
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      steps {
        input message: 'Déployer en production ?', ok: 'Déployer'
        echo "Déploiement production simulé de ${IMAGE}:${IMAGE_TAG}"
      }
    }
  }

  post {
    always {
      sh 'docker logout "$REGISTRY" || true'
      cleanWs()
    }
    success {
      echo "SUCCÈS : ${IMAGE}:${IMAGE_TAG} construite, scannée et validée (branche ${env.BRANCH_NAME})."
    }
    failure {
      echo "ÉCHEC : le pipeline a échoué sur ${env.BRANCH_NAME}, build #${env.BUILD_NUMBER}. Consultez les logs."
    }
  }
}
