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

StudentApp/Dockerfile

FROM maven:3.9.9-eclipse-temurin-17 AS build
WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package

FROM eclipse-temurin:17-jre
WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

CMD ["java", "-cp", "app.jar", "com.example.App"]

clone java project in local folder and create dockerfile and open terminal in that folder and do:
docker build -t studentapp .
docker images
docker run --name studentapp-container studentapp

StudentWeb/Dockerfile

FROM maven:3.9.9-eclipse-temurin-17 AS build
WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package

FROM tomcat:9.0-jdk17-temurin

COPY --from=build /app/target/StudentWeb.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080


clone java project in local folder and create dockerfile and open terminal in that folder and do:
docker build -t studentweb .
docker images
docker run -d --name studentweb-container -p 8085:8080 studentweb
Open your browser:
http://localhost:8085

