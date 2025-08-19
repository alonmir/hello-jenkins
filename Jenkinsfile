pipeline {
  agent any
  options { timestamps() }
  stages {
    stage('Checkout') {
      steps {
        // כשנריץ "Pipeline from SCM" ג'נקינס יעשה checkout לבד.
        echo 'Checked out from Git by Jenkins'
      }
    }
    stage('Build') {
      steps {
        sh 'mkdir -p out && javac -d out src/Hello.java'
      }
    }
    stage('Test') {
      steps {
        sh '''
          set -e
          OUT=$(java -cp out Hello)
          echo "Program output: $OUT"
          case "$OUT" in
            *"Hello from Jenkins!"*) echo "Test OK" ;;
            *) echo "Test FAILED"; exit 1 ;;
          esac
        '''
      }
    }
  }
  post {
    success { echo '✅ Build & Test passed' }
    failure { echo '❌ Build or Test failed' }
  }
}
