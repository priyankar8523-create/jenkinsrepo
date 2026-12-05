pipeline {
  agent any
  stages {
    stage('Info') {
      steps {
        echo "Branch: ${env.BRANCH_NAME}, Build: ${env.BUILD_NUMBER}"
        sh 'ls -l'
      }
    }
    stage('Test') {
      steps { sh 'test -s index.html && echo "Test passed"' }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps { echo 'Deploying only from main' }
    }
  }
}
