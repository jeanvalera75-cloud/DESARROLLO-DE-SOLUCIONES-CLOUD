
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install dependencies') {
            steps {
                bat 'python --version'
                bat 'python -m pip install boto3'
                bat 'python -c "import boto3; print(boto3.__version__)"'
            }
        }

        stage('Test') {
            steps {
                bat 'python -m unittest discover -s tests -v'
            }
        }

        stage('Package') {
            steps {
                bat 'python scripts/pack.py'
            }
        }

        stage('Deploy local') {
            steps {
                bat 'python scripts/deploy_local.py'
            }
        }

        stage('Smoke') {
            steps {
                script {
                    def url = bat(
                        script: '@python -c "import json; print(json.load(open(\'local-output.json\'))[\'url_container\'])"',
                        returnStdout: true
                    ).trim()

                    bat "python scripts/smoke_retos.py \"${url}\""
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/function.zip', fingerprint: true
        }
    }
}

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat 'python -m unittest discover -s tests -v'
            }
        }

        stage('Package') {
            steps {
                bat 'python scripts/pack.py'
            }
        }

        stage('Deploy local') {
            steps {
                bat 'python scripts/deploy_local.py'
            }
        }

        stage('Smoke') {
            steps {
                script {
                    def url = bat(
                        script: '@python -c "import json; print(json.load(open(\'local-output.json\'))[\'url_container\'])"',
                        returnStdout: true
                    ).trim()

                    bat "python scripts/smoke_retos.py \"${url}\""
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/function.zip', fingerprint: true
        }
    }
}
