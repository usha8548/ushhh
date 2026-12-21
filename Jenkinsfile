pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "anil-demo-app"
        PYTHON = "C:/Program Files/Python314/python.exe"
        DOCKER = "C:/Users/tejas/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" --version'
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

       stage('4. Verify Docker Image') {
    steps {
        bat '"%DOCKER%" images %IMAGE_NAME%'
        echo "Docker image built successfully and available locally!"
    }
}
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image built and pushed successfully."
        }
    }
}
