```groovy
pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                echo 'Cloning code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application to Tomcat...'

                deploy adapters: [
                    tomcat9(
                        alternativeDeploymentContext: '',
                        credentialsId: 'jenkins',
                        path: '',
                        url: 'http://16.178.122.19:8080'
                    )
                ],
                contextPath: 'pipeline_scm',
                war: '**/*.war'
            }
        }
    }
}
```
