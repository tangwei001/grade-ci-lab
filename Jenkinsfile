pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Install') {
            steps {
                script {
                    if (isUnix()) { sh 'npm ci' } else { bat 'npm.cmd ci' }
                }
            }
        }
        stage('Build') {
            steps {
                script {
                    if (isUnix()) { sh 'npm run build' } else { bat 'npm.cmd run build' }
                }
            }
        }
        stage('API tests') {
            steps {
                script {
                    if (isUnix()) { sh 'npm test' } else { bat 'npm.cmd test' }
                }
            }
            post {
                always { junit 'reports/newman.xml' }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('Deploy to staging') {
            steps {
                script {
                    if (isUnix()) { sh 'npm run deploy' } else { bat 'npm.cmd run deploy' }
                }
            }
        }
    }
}
