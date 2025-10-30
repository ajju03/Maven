pipeline {
    agent any

    tools {
        maven 'Maven-3.9' // the same name you set under Jenkins -> Global Tool Configuration
        jdk 'jdk17'       // if you configured a JDK in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning Repository...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project with Maven...'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging the app into a JAR...'
                sh 'mvn package'
            }
        }

        stage('Post-Build') {
            steps {
                echo 'Build complete ✅'
            }
        }
    }

    post {
        success {
            echo '🎉 Maven build succeeded!'
        }
        failure {
            echo '❌ Build failed. Check logs.'
        }
    }
}

