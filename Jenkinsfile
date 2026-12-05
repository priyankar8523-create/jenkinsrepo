pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/priyankar8523-create/jenkinsrepo.git'
        sh 'ls -l && git log -1 --oneline'
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          set -e
          cat index.html | sudo /usr/bin/tee /var/www/html/index.html > /dev/null
          sudo /usr/bin/chmod 644 /var/www/html/index.html
        '''
      }
    }
    stage('Verify') {
      steps {
        sh '''
          set -e
          curl -sf --max-time 10 http://localhost/ | diff - index.html
          echo "Served page matches the repo file"
        '''
      }
    }
  }
  post {
    success { echo 'Deployed successfully' }
    failure { echo 'Deployment failed, check the console output' }
  }
}

Akshay Babu Ragavan
12:30 PM
pipeline {
  agent any
  stages {
    stage('Info') {
      steps {
        echo "Branch: ${env.BRANCH_NAME}, Build: ${env.BUILD_NUMBER}"
        sh 'ls -l && git log -1 --oneline'
      }
    }
    stage('Test') {
      steps {
        sh '''
          set -e
          test -s index.html
          echo "index.html exists and is not empty"
        '''
      }
    }
    stage('Deploy') {
      when {
        anyOf { branch 'main'; branch 'stg'; branch 'dev' }
      }
      steps {
        script {
          def dirs = [main: '/var/www/html', stg: '/var/www/html/stg', dev: '/var/www/html/dev']
          def urls = [main: '/', stg: '/stg/', dev: '/dev/']
          env.DEPLOY_DIR = dirs[env.BRANCH_NAME]
          env.URL_PATH   = urls[env.BRANCH_NAME]
        }
        sh '''
          set -e
          echo "Deploying $BRANCH_NAME to $DEPLOY_DIR"
          sudo /usr/bin/mkdir -p "$DEPLOY_DIR"
          cat index.html | sudo /usr/bin/tee "$DEPLOY_DIR/index.html" > /dev/null
          sudo /usr/bin/chmod 644 "$DEPLOY_DIR/index.html"
        '''
      }
    }
    stage('Verify') {
      when {
        anyOf { branch 'main'; branch 'stg'; branch 'dev' }
      }
      steps {
        sh '''
          set -e
          curl -sf --max-time 10 "http://localhost${URL_PATH}" | diff - index.html
          echo "Served page matches index.html for branch $BRANCH_NAME"
        '''
      }
    }
  }
  post {
    success { echo "Success on ${env.BRANCH_NAME}" }
    failure { echo "Failed on ${env.BRANCH_NAME}, check the console output" }
  }
}
