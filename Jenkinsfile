pipeline {
    agent any

    environment {
        // Define deployment folder
        DEPLOY_DIR = "C:\\Users\\Public\\DeakinWebApp"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
                git 'https://github.com/<Piya2003-coder>/<your-repo>.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                // For Java web app, compile:
                bat 'javac *.java'
                
                // For Node.js or other web apps, replace with:
                // bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                // For Java JUnit tests:
                // bat 'java -cp .;junit-4.13.2.jar org.junit.runner.JUnitCore YourTestClass'
                
                // For Node.js/JS apps:
                // bat 'npm test'
                
                // Placeholder simple test:
                bat 'echo "Test passed!"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the web application...'
                bat "mkdir \"%DEPLOY_DIR%\""
                
                // Copy all web files to deploy directory
                bat "copy /Y *.html \"%DEPLOY_DIR%\""
                bat "copy /Y *.css \"%DEPLOY_DIR%\""
                bat "copy /Y *.js \"%DEPLOY_DIR%\""
                
                // For Java web apps, copy compiled .class files
                bat "copy /Y *.class \"%DEPLOY_DIR%\""
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Opening deployed application in browser...'
                bat "start \"\" \"%DEPLOY_DIR%\\index.html\""
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check console output for errors.'
        }
    }
}
