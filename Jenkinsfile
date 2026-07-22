pipeline {

    agent any

    environment {

        ACI_URL = 'http://hans-nginx-staging-20260722.eastus.azurecontainer.io/'

        STORAGE_ACCOUNT = credentials('azure-storage-account-name')
        STORAGE_KEY = credentials('azure-storage-key')

        FILE_SHARE = 'webcontent'
    }

    stages {

        stage('Checkout') {

            steps {
                checkout scm
            }
        }

        stage('Deploy to Staging') {

            steps {

                sh '''
                az storage file upload \
                  --account-name $STORAGE_ACCOUNT \
                  --account-key $STORAGE_KEY \
                  --share-name $FILE_SHARE \
                  --source index.html \
                  --path index.html \
                  --overwrite
                '''
            }
        }

        stage('Test Staging') {

            steps {

                sh '''
                sleep 10

                curl -f $ACI_URL > output.html

                grep "Azure File Share Content" output.html
                '''
            }
        }

        stage('Deploy Production') {

            steps {

                sshagent(['aws-prod-key']) {

                    sh '''

                    scp -o StrictHostKeyChecking=no \
                    index.html \
                    ubuntu@10.0.128.230:/tmp/index.html

                    ssh -o StrictHostKeyChecking=no \
                    ubuntu@10.0.128.230 \
                    "sudo cp /tmp/index.html /var/www/html/index.html"

                    scp -o StrictHostKeyChecking=no \
                    index.html \
                    ubuntu@10.0.158.238:/tmp/index.html

                    ssh -o StrictHostKeyChecking=no \
                    ubuntu@10.0.158.238 \
                    "sudo cp /tmp/index.html /var/www/html/index.html"

                    '''
                }
            }
        }
    }

    post {

        success {

            echo 'Pipeline completed successfully.'
        }

        failure {

            echo 'Staging test failed. Production deployment blocked.'
        }
    }
}