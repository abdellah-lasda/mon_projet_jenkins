pipeline {
    agent any

    stages {

        stage('Clonage') {
            steps {
                git(
                    credentialsId: 'github-token',
                    url: 'https://github.com/abdellah-lasda/mon_projet_jenkins.git',
                    branch: 'main'
                )
            }
        }
        stage('Setup') {
            steps {
                sh '''
                    echo "Verification du workspace :"
                    pwd
                    ls -la
                    ls -la src/

                    echo "Execution des tests :"
                    PYTHONPATH="$WORKSPACE" venv/bin/pytest tests/ -v
                '''
            }
        }
        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/pytest tests/'
            }
        }
        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }
        stage('Secrets Scan - Gitleaks') {
            steps {
                sh 'gitleaks detect -s . -v'
            }
        }
        stage('Docker Build + Scan') {
            steps {
                sh '''
                docker build -t mon_app:latest .
                trivy image mon_app:latest
                '''
            }
        }
        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                python3 src/app.py &
                sleep 5
                zap-baseline.py -t http://localhost:5000
                '''
            }
        }
        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }

    post {
        success {
            echo "Pipeline DevSecOps réussi"
        }
        failure {
            echo "Pipeline échoué - faille détectée"
        }
    }
}