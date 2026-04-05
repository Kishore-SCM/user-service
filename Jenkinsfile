// Jenkinsfile for user-service
// @Library imports our shared library by the name registered in Jenkins
@Library('my-shared-library') _
 
pipeline {
    agent any
 
    environment {
        APP_NAME = 'user-service'
    }
 
    stages {
        stage('Build') {
            steps {
                // Calls vars/buildApp.groovy from the shared library
                buildApp(appName: env.APP_NAME, buildTool: 'maven')
            }
        }
        stage('Test') {
            steps {
                // Calls vars/testApp.groovy
                testApp(appName: env.APP_NAME, testType: 'unit')
            }
        }
        stage('Deploy') {
            steps {
                // Calls vars/deployApp.groovy
                deployApp(appName: env.APP_NAME, environment: 'staging')
            }
        }
    }
 
    post {
        success { echo "Pipeline for ${env.APP_NAME} completed successfully!" }
        failure { echo "Pipeline for ${env.APP_NAME} FAILED. Check logs above." }
    }
}
