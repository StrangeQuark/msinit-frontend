pipeline {
    agent { label 'linux-agent' }

    stages {
        stage("Deploy & Health Check") {
            steps {
                script {
                    try {
                        sh "docker compose up --build -d --wait --wait-timeout 600"
                        echo "Compose startup checks passed."
                    } catch (ex) {
                        echo "Unexpected failure: ${ex.getMessage()}"
                        sh(returnStatus: true, script: "docker compose down")
                        throw ex
                    }
                }
            }
        }
    }
}
