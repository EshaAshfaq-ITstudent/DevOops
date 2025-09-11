pipeline {
    agent any

    environment {
        USERNAME = "esha"
        STAGING_SERVER = "192.168.105.201"
    }

    stages {
        stage('Deploy to Staging') {
            steps {
                sh """
                    rsync -av --exclude='Jenkinsfile' ${WORKSPACE}/ ${USERNAME}@${STAGING_SERVER}:/home/esha
                """
            }
        }
    }
}
