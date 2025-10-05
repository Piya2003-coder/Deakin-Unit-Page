pipeline {
    agent any

    environment {
        // Netlify environment variables
        NETLIFY_AUTH_TOKEN = credentials('netlify-auth-token') // stored in Jenkins credentials
        NETLIFY_SITE_ID = '<your-netlify-site-id>'
        BUILD_DIR = 'dist' // or 'build', depending on your app
        PIPELINE_NAME = 'WebApp_CI_CD_Pipeline'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                git 'https://github.com/<Piya2003-coder>/<jenkinsfiel>.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the web application...'
                // For Node.js static web app
                bat 'npm install'
                bat 'npm run build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                // Replace with actual test command for your project
                bat 'npm test'
            }
        }

        stage('Deploy to Netlify') {
            steps {
                echo 'Deploying to Netlify...'
                // Deploy build directory to Netlify
                bat "npx netlify deploy --prod --dir=${BUILD_DIR} --site=${NETLIFY_SITE_ID}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded. Sending success email...'

            // Generate a simple build log as attachment
            bat 'type nul > build.log'  // placeholder for build log; replace with actual log if needed

            // Send email notification
            emailext (
                subject: "${Project} - SUCCESS",
                body: "The pipeline ${Project} has executed successfully.\n\nBuild log attached for reference.",
                to: 'team@example.com',
                attachmentsPattern: 'build.log'
            )
        }

        failure {
            echo 'Pipeline failed. Sending failure email...'

            // Generate a simple failure log as attachment
            bat 'type nul > build.log'  // placeholder; replace with actual log

            emailext (
                subject: "${Project} - FAILURE",
                body: "The pipeline ${Project} has failed. Please check the console output for details.\n\nBuild log attached for reference.",
                to: 'team@gmail.com',
                attachmentsPattern: 'build.log'
            )
        }
    }
}
