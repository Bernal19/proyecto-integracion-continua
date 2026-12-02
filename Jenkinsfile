pipeline {
  agent {
    node {
      label 'built-in'
      customWorkspace '/var/jenkins_home/workspace/gestion-ci'
    }
  }

  options {
    timestamps()
    skipDefaultCheckout(true)
    buildDiscarder(logRotator(numToKeepStr: '15'))
  }

  environment {
    COMPOSE_FILE = 'compose.ci.yaml'
    APP_IMAGE = "gestion-productos:${BUILD_NUMBER}"
    DB_IMAGE = "gestion-productos-db:${BUILD_NUMBER}"
    NODE_TEST_IMAGE = 'node:22.11.0-alpine3.20'
    CI_NETWORK = 'gestion_ci_net'
    APP_URL = 'http://app:3000'
    POSTGRES_USER = 'productos_user'
    POSTGRES_DB = 'productos_db'
  }

  triggers {
    pollSCM('H/5 * * * *')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh '''
          set -eu
          echo "DOCKER_HOST=${DOCKER_HOST:-unset}"
          echo "DOCKER_TLS_VERIFY=${DOCKER_TLS_VERIFY:-unset}"
          sha="$(git rev-parse --short=7 HEAD)"
          echo "APP_IMAGE=${APP_IMAGE}"
          echo "DB_IMAGE=${DB_IMAGE}"
          echo "COMMIT_SHA=${sha}"
          docker version
          docker build -t "$APP_IMAGE" -t "gestion-productos:${sha}" .
          docker build -t "$DB_IMAGE" -t "gestion-productos-db:${sha}" -f db/Dockerfile db
          docker pull "$NODE_TEST_IMAGE"
          docker image inspect "$APP_IMAGE" >/dev/null
          docker image inspect "$DB_IMAGE" >/dev/null
          docker image inspect "gestion-productos:${sha}" >/dev/null
          docker image inspect "gestion-productos-db:${sha}" >/dev/null
        '''
      }
    }

    stage('Test') {
      steps {
        withCredentials([string(credentialsId: 'postgres-ci-password', variable: 'POSTGRES_PASSWORD')]) {
          sh '''
            set -eu
            workdir="$(pwd)"
            docker run --rm \
              -v "$workdir:$workdir" \
              -w "$workdir" \
              "$NODE_TEST_IMAGE" \
              rm -rf node_modules
            npm ci
            npm test
            docker compose -f "$COMPOSE_FILE" up -d --build --wait --wait-timeout 120
            docker compose -f "$COMPOSE_FILE" ps
            app_health="$(docker inspect --format='{{.State.Health.Status}}' gestion-ci-app)"
            db_health="$(docker inspect --format='{{.State.Health.Status}}' gestion-ci-db)"
            echo "salud app=$app_health db=$db_health"
            test "$app_health" = "healthy"
            test "$db_health" = "healthy"
            docker compose -f "$COMPOSE_FILE" exec -T app node -e "require('dns').lookup('db', (err, address) => { if (err || !address) { console.error(err || 'sin direccion'); process.exit(1); } console.log('hostname db resuelve a ' + address); })"
            docker run --rm \
              --network "$CI_NETWORK" \
              -v "$workdir:$workdir" \
              -w "$workdir" \
              -u 1000:1000 \
              -e HOME=/tmp \
              -e npm_config_cache=/tmp/npm-cache \
              -e APP_URL="$APP_URL" \
              "$NODE_TEST_IMAGE" \
              sh -c "npm ci && npm run test:integration"
          '''
        }
      }
    }
  }

  post {
    always {
      withCredentials([string(credentialsId: 'postgres-ci-password', variable: 'POSTGRES_PASSWORD')]) {
        sh '''
          set +e
          docker compose -f compose.ci.yaml ps
          docker compose -f compose.ci.yaml logs --tail 80 app
          docker compose -f compose.ci.yaml logs --tail 40 db
          docker compose -f compose.ci.yaml down
          exit 0
        '''
      }
    }
    success {
      echo 'Pipeline correcto: imagen construida y pruebas superadas.'
    }
    failure {
      echo 'Pipeline fallido. Revise Checkout, Build o Test. No se eliminaron volumenes con -v.'
    }
  }
}
