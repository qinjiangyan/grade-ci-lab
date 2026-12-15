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
        steps { powershell 'npm.cmd ci --prefer-offline --no-audit --no-fund' }
    }
    stage('Build') {
        steps { powershell 'npm.cmd run build' }
    }
    stage('API tests') {
        steps { powershell 'npm.cmd test' }
        post {
            always { junit 'reports/newman.xml' }
        }
    }
    stage('Archive') {
        steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
    }
    stage('Deploy to staging') {
        steps { powershell 'npm.cmd run deploy' }
    }
}
}
