pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps {
        echo "Build step executed"
      }
    }
    stage('Test') {
      steps {
        echo "Test step executed"
      }
    }
  }
}
