pipeline {
    agent any

    stages {
        stage('Clone GitHub Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/manisha2113/Maven-Lab.git'
            }
        }

        stage('Build Java Project') {
            steps {
                bat 'mvn clean install -f StudentApp/pom.xml'
            }
        }

        stage('Build Web Project') {
            steps {
                bat 'mvn clean package -f StudentWeb/pom.xml'
            }
        }
    }
}
