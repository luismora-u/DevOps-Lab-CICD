// ============================================================================
// Pipeline de Entrega Continua (CD) - Laboratorio DevOps
//
// Etapas: build + pruebas -> analisis SonarQube -> escaneo Snyk ->
//         construccion de imagen Docker -> despliegue en Kubernetes.
//
// Requisitos en Jenkins:
//   - Herramienta Maven configurada (Manage Jenkins > Tools) o usar mvnw.
//   - Credenciales: 'sonar-token' (Secret text), 'snyk-token' (Secret text).
//   - Acceso al socket de Docker y a kubectl/kubeconfig del cluster.
// ============================================================================
pipeline {
  agent any

  environment {
    APP_DIR      = 'app'
    IMAGE        = 'registraduria-app'
    IMAGE_TAG    = "1.0.${BUILD_NUMBER}"
    SONAR_HOST   = 'http://sonarqube:9000'
  }

  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build & Test') {
      steps {
        dir("${APP_DIR}") {
          sh 'mvn -B clean verify'
        }
      }
      post {
        always {
          junit "${APP_DIR}/target/surefire-reports/*.xml"
        }
      }
    }

    stage('Analisis SonarQube') {
      steps {
        dir("${APP_DIR}") {
          withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
            sh """
              mvn -B sonar:sonar \
                -Dsonar.host.url=${SONAR_HOST} \
                -Dsonar.token=${SONAR_TOKEN} \
                -Dsonar.projectKey=registraduria
            """
          }
        }
      }
    }

    stage('Escaneo de seguridad (Snyk)') {
      steps {
        dir("${APP_DIR}") {
          withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) {
            // No falla el pipeline por hallazgos: solo reporta (|| true)
            sh 'snyk auth $SNYK_TOKEN && snyk test --all-projects || true'
          }
        }
      }
    }

    stage('Construir imagen Docker') {
      steps {
        dir("${APP_DIR}") {
          sh "docker build -t ${IMAGE}:${IMAGE_TAG} -t ${IMAGE}:latest ."
        }
      }
    }

    stage('Desplegar en Kubernetes') {
      steps {
        sh """
          kubectl apply -f k8s/namespace.yaml
          kubectl -n devops-lab set image deployment/registraduria registraduria=${IMAGE}:${IMAGE_TAG} --record || \
            kubectl apply -f k8s/deployment.yaml
          kubectl apply -f k8s/service.yaml
          kubectl -n devops-lab rollout status deployment/registraduria --timeout=120s
        """
      }
    }
  }

  post {
    success { echo "Despliegue OK - imagen ${IMAGE}:${IMAGE_TAG}" }
    failure { echo 'El pipeline fallo: revisar la etapa marcada en rojo.' }
  }
}
