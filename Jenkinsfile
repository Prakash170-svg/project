pipeline {
    agent any
    tools{
        jdk 'java-17'
        maven 'Maven3.9'
    }
    environment {
        SCANNER_HOME=tool 'sonar-scanner'
    }
     stages{
        stage("Git Checkout"){
            steps{
                git branch: 'master', changelog: false, poll: false, url: 'https://github.com/devops-with-Git/LoginWebAppApplicationWith-Docker.git'
            }
        }
        stage("Compile"){
            steps{
                sh "mvn clean compile"
            }
        }
         stage("Test Cases"){
            steps{
                sh "mvn test"
            }
        }
        stage('Sonarqube Analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh '''
                      $SCANNER_HOME/bin/sonar-scanner \
                      -Dsonar.projectName=Loginwebapp \
                      -Dsonar.projectKey=Loginwebapp
                    '''
                }
            }
        }

        stage("Build war file"){
            steps{
                sh " mvn clean install"
            }
        }
       stage("Docker Build and Push") {
    steps {
        script {
            withDockerRegistry(credentialsId: 'Docker-Hub', toolName: 'docker') {
                sh """
                docker build -t prakash170/loginwebappseven:latest .
                docker push prakash170/loginwebappseven:latest
                """
            }
        }
    }
}
        stage("TRIVY"){
            steps{
                sh "trivy image prakash170/loginwebappseven:latest > trivyimage.txt"
            }
        } 
        stage("Deploy using Docker container"){
            steps{
                sh "docker run -d --name=loginwebseven1 -p 8083:8080 prakash170/loginwebappseven:latest"
            }
        }       
}
post {
     always {
        emailext attachLog: true,
            subject: "'${currentBuild.result}'",
            body: "Project: ${env.JOB_NAME}<br/>" +
                "Build Number: ${env.BUILD_NUMBER}<br/>" +
                "URL: ${env.BUILD_URL}<br/>",
            to: 'learn.with.aws.devops@gmail.com',  
            attachmentsPattern: 'trivyimage.txt'
        }
    }
}
