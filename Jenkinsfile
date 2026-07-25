pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                git branch :'main',
                url :'https://github.com/Manan123-coder/jenkins.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
    }
}
