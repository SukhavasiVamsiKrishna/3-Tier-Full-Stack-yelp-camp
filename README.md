# Yelp Camp Web Application

This web application allows users to add, view, access, and rate campgrounds by location. It is based on "The Web Developer Bootcamp" by Colt Steele, but includes several modifications and bug fixes. The application leverages a variety of technologies and packages, such as:

- **Node.js with Express**: Used for the web server.
- **Bootstrap**: For front-end design.
- **Mapbox**: Provides a fancy cluster map.
- **MongoDB Atlas**: Serves as the database.
- **Passport package with local strategy**: For authentication and authorization.
- **Cloudinary**: Used for cloud-based image storage.
- **Helmet**: Enhances application security.
- ...

## Setup Instructions

To get this application up and running, you'll need to set up accounts with Cloudinary, Mapbox, and MongoDB Atlas. Once these are set up, create a `.env` file in the same folder as `app.js`. This file should contain the following configurations:

```sh
CLOUDINARY_CLOUD_NAME=[Your Cloudinary Cloud Name]
CLOUDINARY_KEY=[Your Cloudinary Key]
CLOUDINARY_SECRET=[Your Cloudinary Secret]
MAPBOX_TOKEN=[Your Mapbox Token]
DB_URL=[Your MongoDB Atlas Connection URL]
SECRET=[Your Chosen Secret Key] # This can be any value you prefer
```

After configuring the .env file, you can start the project by running:
```sh
docker compose up
```

## Application Screenshots
![](./images/home.jpg)
![](./images/campgrounds.jpg)
![](./images/register.jpg)

## Pipeline script


pipeline {
    agent {
        node {
            label 'dev'
        }
    }

    environment {
        scannerHome = tool 'mysonar'
    }

    stages {
        stage('code') {
            steps {
                git branch: 'main',
                    credentialsId: 'Dev',
                    url: 'https://github.com/SukhavasiVamsiKrishna/3-Tier-Full-Stack-yelp-camp.git'
            }
        }

        stage('CQA') {
            steps {
                withSonarQubeEnv('mysonar') {
                    sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=campground -Dsonar.projectName=campground"
                }
            }
        }
        stage('QualityGates') {
            steps {
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
            }
        }
        stage('image') {
            steps {
                sh "docker compose build"
            }
        }
        stage('deploy') {
            steps {
                withCredentials([
                string(credentialsId: 'CLOUDINARY_CLOUD_NAME', variable: 'CLOUDINARY_CLOUD_NAME'),
                string(credentialsId: 'CLOUDINARY_KEY', variable: 'CLOUDINARY_KEY'),
                string(credentialsId: 'CLOUDINARY_SECRET', variable: 'CLOUDINARY_SECRET'),
                string(credentialsId: 'MAPBOX_TOKEN', variable: 'MAPBOX_TOKEN'),
                string(credentialsId: 'DB_URL', variable: 'DB_URL')
                ]) {
                sh 'docker run -d --name app-cont -p 3000:3000 -e CLOUDINARY_CLOUD_NAME -e CLOUDINARY_KEY -e CLOUDINARY_SECRET -e MAPBOX_TOKEN -e DB_URL mydeployment-nodejs'
            }
        }
        }
        stage('status') {
            steps {
                sh 'docker compose ps'
            }
        }
    }
}
