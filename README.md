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

dockerhub
Part 3 — Push both images to Docker Hub
Step 1: Create Docker Hub repositories
Go to Docker Hub and log in.

Create two repositories:
- studentapp
- studentweb
Choose visibility Public.
Step 2: Login from your terminal
docker login
Step 3: Tag the images
Replace YOUR_DOCKERHUB_USERNAME with your actual Docker Hub username.
docker tag studentapp YOUR_DOCKERHUB_USERNAME/studentapp:latest
docker tag studentweb YOUR_DOCKERHUB_USERNAME/studentweb:latest
Step 4: Push the images
Push the Java application:
docker push YOUR_DOCKERHUB_USERNAME/studentapp:latest

Push the web application:
docker push YOUR_DOCKERHUB_USERNAME/studentweb:latest
Part 4 — Verify from Docker Hub
Go to your Docker Hub profile → Repositories.
You should see both images:
studentapp
studentweb

Part 5 — Test by pulling the images
To prove your pushed images are available, remove your local images (only after your push succeeds):
docker rmi YOUR_DOCKERHUB_USERNAME/studentapp:latest
docker rmi YOUR_DOCKERHUB_USERNAME/studentweb:latest

Pull them again from Docker Hub:
docker pull YOUR_DOCKERHUB_USERNAME/studentapp:latest
docker pull YOUR_DOCKERHUB_USERNAME/studentweb:latest

Run the Java app:
docker run --rm YOUR_DOCKERHUB_USERNAME/studentapp:latest

Run the web app:
docker run -d --name webtest -p 8085:8080 YOUR_DOCKERHUB_USERNAME/studentweb:latest

Open:

http://localhost:8085

calci:
const a = 10;
const operator = "+";
const b = 20;

let result;

switch (operator) {
  case "+":
    result = a + b;
    break;
  case "-":
    result = a - b;
    break;
  case "*":
    result = a * b;
    break;
  case "/":
    result = b !== 0 ? a / b : "Cannot divide by zero";
    break;
  default:
    result = "Invalid operator";
}

console.log("Result:", result);

docker:
FROM node:22-alpine

WORKDIR /app

COPY cal.js .

CMD ["node", "cal.js"]

# 1. Build local image
docker build -t calci .

# 2. Verify local image
docker images

# 3. Run local image
docker run calci

# 4. Login to Docker Hub
docker login

# 5. Tag image
docker tag calci:latest yourusername/calci:v1

# 6. Verify tagged image
docker images

# 7. Push image
docker push yourusername/calci:v1

# 8. Pull image
docker pull yourusername/calci:v1

# 9. Run pulled image
docker run yourusername/calci:v1
