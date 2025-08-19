pipeline {
  agent any
  options { timestamps() }

  stages {
    stage('Checkout') {
      steps {
        // מושך את הקוד מהרפו שמוגדר ל־job (Pipeline from SCM)
        checkout scm
        sh 'pwd && ls -R'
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

