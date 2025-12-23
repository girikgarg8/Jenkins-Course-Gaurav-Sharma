pipeline {
    agent any
    
    tools {
        maven 'Maven'
    }
    
    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/girikgarg8/spring-boot-war-example.git'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'mvn test'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building WAR file...'
                sh 'mvn clean install -DskipTests'
                
                // Archive the WAR artifact
                archiveArtifacts artifacts: 'target/*.war', 
                                 fingerprint: true
            }
        }
        
        stage('Pre-prod Deploy') {
            steps {
                echo 'Deploying to Pre-prod Tomcat...'
                
                deploy adapters: [
                    tomcat9(
                        credentialsId: '5f77ac55-14fd-4ca8-b7e0-9e72de57074e',
                        url: 'http://52.66.231.94:8080' // public IP of EC2 instance where Tomcat server is deployed
                    )
                ],
                contextPath: 'app',
                war: '**/*.war'
            }
        }
        
        stage('Prod Deployment Approval') {
            input {
                message 'Go ahead with prod deployment?'
                ok 'Deploy to Production'
                submitter 'girik'
            }
            steps {
                echo 'Production deployment approved!'
            }
        }
        
        stage('Prod Deploy') {
            steps {
                echo 'Deploying to Prod Tomcat...'
                
                deploy adapters: [
                    tomcat9(
                        credentialsId: '5f77ac55-14fd-4ca8-b7e0-9e72de57074e',
                        url: 'http://52.66.231.94:8080' // keeping it same as pre-prod just for demo
                    )
                ],
                contextPath: 'app',
                war: '**/*.war'
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        aborted {
            echo 'Pipeline was aborted by user'
        }
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
    }
}
