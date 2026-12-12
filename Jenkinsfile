pipeline {
  agent none
  stages {
    stage('Job1: Build') {
      agent { label 'test' }
      steps {
        sh 'docker build -t website:${BUILD_NUMBER} .'
      }
    }
    stage('Job2: Test') {
      agent { label 'test' }
      steps {
        sh '''
          docker rm -f website-test || true
          docker run -d --name website-test -p 80:80 website:${BUILD_NUMBER}
          for i in 1 2 3 4 5 6 7 8 9 10; do
            curl -fsS http://localhost/ > /dev/null && echo "TEST PASSED" && exit 0
            sleep 2
          done
          echo "TEST FAILED"; exit 1
        '''
      }
    }
    stage('Job3: Prod') {
      when { beforeAgent true; branch 'master' }
      agent { label 'prod' }
      steps {
        sh '''
          docker build -t website:${BUILD_NUMBER} .
          docker rm -f website-prod || true
          docker run -d --name website-prod -p 80:80 website:${BUILD_NUMBER}
        '''
      }
    }
  }
}
