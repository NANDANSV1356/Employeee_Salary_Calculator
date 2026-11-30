pipeline {
    agent any

    triggers {
        githubPush()
    }

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/NANDANSV3106/Employeee_Salary_Calculator'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Tests') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
                        mvn sonar:sonar ^
                        -Dsonar.projectKey=Simple-Calculator-114 ^
                        -Dsonar.projectName="Simple Calculator 114"
                    '''
                }
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully.'
        }
        failure {
            echo 'CI pipeline failed. Check Console Output.'
        }
        always {
            junit testResults: 'target/surefire-reports/*.xml',
                allowEmptyResults: true
            archiveArtifacts artifacts: 'target/*.jar',
                allowEmptyArchive: true
        }
    }
}