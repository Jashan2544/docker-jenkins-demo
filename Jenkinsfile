```groovy
def runCmd(String cmd, boolean ignoreErrors = false) {
    int rc = isUnix() ?
        sh(script: cmd, returnStatus: true) :
        bat(script: cmd, returnStatus: true)

    if (rc != 0 && !ignoreErrors) {
        error("Command failed: ${cmd}")
    }
}

pipeline {
    agent any

    environment {
        IMAGE = "jashan2544/devops-web"
        TAG = "${env.BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                runCmd("docker build -t ${IMAGE}:${TAG} -t ${IMAGE}:latest .")
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    runCmd("docker login -u ${DH_USER} -p ${DH_PASS}")
                    runCmd("docker push ${IMAGE}:${TAG}")
                    runCmd("docker push ${IMAGE}:latest")
                }
            }
        }

        stage('Deploy') {
            steps {
                runCmd("docker rm -f devops-web", true)
                runCmd("docker run -d --name devops-web -p 8081:80 ${IMAGE}:${TAG}")
            }
        }
    }
}
```