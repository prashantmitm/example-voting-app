pipeline {
  agent {
    kubernetes {
      yamlFile 'build-agent.yaml'
    }
  }

  stages {
    stage('Build') {
      steps {
        container('python') {
          echo 'Compiling vote app'
          dir('vote') {
            sh 'pip install -r requirements.txt'
          }
        }
      }
    }

    stage('Static Analysis') {
      parallel {
        stage('Unit Test') {
          steps {
            container('python') {
              echo 'Running Unit Tests on vote app'
              dir('vote') {
                sh 'pip install -r requirements.txt'
                sh 'nosetests -v'
              }
            }
          }
        }
        stage('SCA') {
          steps {
            container('maven') {
              catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                sh 'mvn org.owasp:dependency-check-maven:check -f worker/pom.xml'
              }
            }
          }
          post {
            always {
              archiveArtifacts allowEmptyArchive: true,
                artifacts: 'worker/target/dependency-check-report.html',
                fingerprint: true,
                onlyIfSuccessful: true
            }
          }
        }
      }
    }

    stage('Docker BnP') {
      steps {
        container('kaniko') {
          echo 'Packaging vote app with kaniko'
          sh "/kaniko/executor -f `pwd`/vote/Dockerfile -c `pwd`/vote --insecure --skip-tls-verify --cache=true --destination=docker.io/xxxxxx/vote:v${env.BUILD_ID} --destination=docker.io/xxxxxx/vote:dev --destination=docker.io/xxxxxx/vote:latest"
        }
      }
    }
  }

  post {
    always {
      echo 'Pipeline for vote is complete..'
    }
  }
}
