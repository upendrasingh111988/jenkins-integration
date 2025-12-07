pipeline {
    agent any

    tools {
        maven 'maven_3_9_6'   // Make sure this exists in Global Tools
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/upendrasingh111988/jenkins-integration.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -v'
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
