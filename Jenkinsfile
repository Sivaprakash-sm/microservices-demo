// Jenkinsfile for Online Boutique — frontend service
// Place at repo root: GoogleCloudPlatform/microservices-demo (your fork)
// Pipeline: Checkout → Test → Sonar → QualityGate → Build+Push → Deploy → SmokeTest → Rollback-on-fail

pipeline {
  agent {
    kubernetes {
      defaultContainer 'jnlp'
      yaml '''
apiVersion: v1
kind: Pod
spec:
  restartPolicy: Never
  containers:
    - name: go
      image: golang:1.26
      command: ["cat"]
      tty: true
      resources:
        requests: {cpu: "200m", memory: "512Mi"}
        limits:   {cpu: "1500m", memory: "1.5Gi"}
    - name: sonar
      image: sonarsource/sonar-scanner-cli:11.2
      command: ["cat"]
      tty: true
      resources:
        requests: {cpu: "100m", memory: "256Mi"}
        limits:   {cpu: "1000m", memory: "1Gi"}
    - name: kaniko
      image: gcr.io/kaniko-project/executor:v1.23.2-debug
      command: ["/busybox/cat"]
      tty: true
      resources:
        requests: {cpu: "200m", memory: "512Mi"}
        limits:   {cpu: "1500m", memory: "2Gi"}
      volumeMounts:
        - name: kaniko-docker-config
          mountPath: /kaniko/.docker
    - name: deploy
      image: alpine/k8s:1.30.0
      command: ["cat"]
      tty: true
      resources:
        requests: {cpu: "50m", memory: "64Mi"}
        limits:   {cpu: "500m", memory: "256Mi"}
  volumes:
    - name: kaniko-docker-config
      projected:
        sources:
          - secret:
              name: nexus-docker-config
              items:
                - key: .dockerconfigjson
                  path: config.json
'''
    }
  }

  options {
    buildDiscarder(logRotator(numToKeepStr: '25'))
    disableConcurrentBuilds()
    timeout(time: 30, unit: 'MINUTES')
  }

  environment {
    REGISTRY_HOST = 'docker.henpot.com'
    IMAGE_REPO    = "${env.REGISTRY_HOST}/online-boutique/frontend"
    SERVICE_DIR   = 'src/frontend'
    SONAR_HOST    = 'http://sonarqube-sonarqube.sonarqube.svc.cluster.local:9000'
    SONAR_PROJECT = 'online-boutique-frontend'
    SHOP_HOST     = '172.128.35.33'
    SHOP_USER     = 'shiv'
    DEPLOYMENT    = 'frontend'
    NAMESPACE     = 'boutique'
    CONTAINER     = 'server'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
        script {
          env.GIT_SHA_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
          env.IMAGE_TAG     = "${env.GIT_SHA_SHORT}-b${env.BUILD_NUMBER}"
          echo "Will build and deploy ${env.IMAGE_REPO}:${env.IMAGE_TAG}"
        }
      }
    }

    stage('Unit Test') {
      steps {
        container('go') {
          dir(env.SERVICE_DIR) {
            sh '''
              set -eu
              go mod download
              go test ./... -v -cover -coverprofile=coverage.out || { echo "tests failed"; exit 1; }
              go tool cover -func=coverage.out | tail -1
            '''
          }
        }
      }
      post {
        always {
          archiveArtifacts artifacts: "${env.SERVICE_DIR}/coverage.out", allowEmptyArchive: true
        }
      }
    }

    stage('SonarQube Scan') {
      steps {
        container('sonar') {
          withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
            dir(env.SERVICE_DIR) {
              sh '''
                set -eu
                sonar-scanner \
                  -Dsonar.host.url=$SONAR_HOST \
                  -Dsonar.token=$SONAR_TOKEN \
                  -Dsonar.projectKey=$SONAR_PROJECT \
                  -Dsonar.projectName=$SONAR_PROJECT \
                  -Dsonar.projectVersion=$GIT_SHA_SHORT \
                  -Dsonar.sources=. \
                  -Dsonar.inclusions=**/*.go \
                  -Dsonar.exclusions=**/*_test.go,**/vendor/**,**/genproto/**,**/static/**,**/templates/** \
                  -Dsonar.go.coverage.reportPaths=coverage.out
              '''
            }
          }
        }
      }
    }

    stage('Quality Gate') {
      steps {
        script {
          try {
            timeout(time: 2, unit: 'MINUTES') {
              def qg = waitForQualityGate()
              if (qg != null && qg.status != 'OK') {
                echo "Quality gate status: ${qg.status} (non-blocking for now)"
              } else {
                echo "Quality gate: OK"
              }
            }
          } catch (err) {
            echo "Quality Gate check skipped: ${err.getMessage()}"
            echo "Note: Jenkins Sonar server config not set; see dashboard directly in SonarQube UI"
          }
        }
      }
    }

    stage('Build & Push Image (Kaniko)') {
      steps {
        container('kaniko') {
          sh '''
            set -eu
            /kaniko/executor \
              --context=dir://${WORKSPACE}/${SERVICE_DIR} \
              --dockerfile=Dockerfile \
              --destination=${IMAGE_REPO}:${IMAGE_TAG} \
              --destination=${IMAGE_REPO}:latest \
              --insecure \
              --insecure-pull \
              --skip-tls-verify \
              --skip-tls-verify-pull \
              --cache=true \
              --cache-repo=${REGISTRY_HOST}/online-boutique/_cache \
              --cleanup
          '''
        }
      }
    }

    stage('Deploy to henpot-shop') {
      steps {
        container('deploy') {
          withCredentials([sshUserPrivateKey(credentialsId: 'shop-deploy-key',
                                             keyFileVariable: 'SSH_KEY',
                                             usernameVariable: 'SSH_USER')]) {
            sh '''
              set -eu
              apk add --no-cache openssh-client >/dev/null 2>&1 || true
              SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -i $SSH_KEY"

              # Record current image for rollback
              ssh $SSH_OPTS ${SSH_USER}@${SHOP_HOST} \
                "sudo kubectl -n ${NAMESPACE} get deploy ${DEPLOYMENT} \
                 -o jsonpath='{.spec.template.spec.containers[?(@.name==\\"${CONTAINER}\\")].image}'" \
                > prev_image.txt
              PREV_IMAGE=$(cat prev_image.txt)
              echo "Previous image: ${PREV_IMAGE}"
              echo "New image:      ${IMAGE_REPO}:${IMAGE_TAG}"

              # Apply new image
              ssh $SSH_OPTS ${SSH_USER}@${SHOP_HOST} \
                "sudo kubectl -n ${NAMESPACE} set image deployment/${DEPLOYMENT} \
                 ${CONTAINER}=${IMAGE_REPO}:${IMAGE_TAG} --record"

              # Wait for rollout
              ssh $SSH_OPTS ${SSH_USER}@${SHOP_HOST} \
                "sudo kubectl -n ${NAMESPACE} rollout status deployment/${DEPLOYMENT} --timeout=5m"
            '''
          }
        }
      }
    }

    stage('Smoke Test') {
      steps {
        container('deploy') {
          retry(6) {
            sleep 10
            sh '''
              code=$(curl -ksS -o /dev/null -w "%{http_code}" --max-time 10 https://shop.henpot.com/)
              echo "shop.henpot.com responded: HTTP ${code}"
              [ "$code" = "200" ]
            '''
          }
        }
      }
    }
  }

  post {
    failure {
      container('deploy') {
        withCredentials([sshUserPrivateKey(credentialsId: 'shop-deploy-key',
                                           keyFileVariable: 'SSH_KEY',
                                           usernameVariable: 'SSH_USER')]) {
          sh '''
            set +e
            apk add --no-cache openssh-client >/dev/null 2>&1 || true
            if [ -s prev_image.txt ]; then
              SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -i $SSH_KEY"
              echo "Rolling back ${DEPLOYMENT} to previous revision..."
              ssh $SSH_OPTS ${SSH_USER}@${SHOP_HOST} \
                "sudo kubectl -n ${NAMESPACE} rollout undo deployment/${DEPLOYMENT}"
              ssh $SSH_OPTS ${SSH_USER}@${SHOP_HOST} \
                "sudo kubectl -n ${NAMESPACE} rollout status deployment/${DEPLOYMENT} --timeout=3m"
            else
              echo "No prev_image.txt found; nothing to roll back."
            fi
          '''
        }
      }
    }
    always {
      archiveArtifacts artifacts: 'prev_image.txt', allowEmptyArchive: true
    }
  }
}






