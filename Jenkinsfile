pipeline {

    agent any

    // --------------------
    // Environment Variables
    // --------------------
    environment {
        APP_VERSION = "1.0.0"
    }

    // --------------------
    // Pipeline Parameters
    // --------------------
    parameters {
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run the test stage?')
    }

    // --------------------
    // Required Tools
    // --------------------
    tools {
        maven 'maven3'   // MUST match Jenkins tool name under Manage Jenkins → Tools
    }

    stages {

        // --------------------
        // Build Stage
        // --------------------
        stage('Build') {
            steps {
                echo "Starting Build Stage..."
                echo "App Version: ${APP_VERSION}"

                script {
                    // For Windows use bat
                    if (isUnix()) {
                        sh "mvn -v"
                    } else {
                        bat "mvn -v"
                    }
                }
            }
        }

        // --------------------
        // Test Stage (Conditional)
        // --------------------
        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                echo "Running Tests..."

                script {
                    if (isUnix()) {
                        sh "echo Running sample tests..."
                    } else {
                        bat "echo Running sample tests..."
                    }
                }
            }
        }

        // --------------------
        // Deploy Stage
        // --------------------
        stage('Deploy') {
            steps {
                echo "Deploying Application..."
                
                script {
                    if (isUnix()) {
                        sh "echo Deploy Complete!"
                    } else {
                        bat "echo Deploy Complete!"
                    }
                }
            }
        }
    }

    // --------------------
    // Post Build Actions
    // --------------------
    post {
        always {
            echo "Pipeline finished (success or fail)."
        }
        success {
            echo "✔ SUCCESS: All stages completed."
        }
        failure {
            echo "❌ FAILURE: Something went wrong."
        }
    }
}

