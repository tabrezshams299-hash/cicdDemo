
pipeline {

    // 1. Where should Jenkins execute this pipeline?
    agent any

    // 2. Configure tools
    tools {
        jdk 'JDK21'
        maven 'Maven310'
    }

    // 3. Environment variables
    environment {
        APP_NAME = 'springboot-app'
        IMAGE_NAME = 'springboot-app:latest'
    }

    // 4. Pipeline stages
    stages {

        // Stage 1: Get source code
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/tabrezshams299-hash/cicdDemo.git'
            }
        }

        // Stage 2: Compile application
        stage('Compile') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // Stage 3: Run unit tests
        stage('Unit Tests') {
            steps {
                bat 'mvn test'
            }
        }

        // Stage 4: Package application
        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        // Stage 5: Archive generated JAR
        stage('Archive Artifact') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )
            }
        }

        // Stage 6: Build Docker image
        stage('Docker Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }
		
		stage('Deploy') {
    steps {
        bat 'docker stop springboot-container || exit /b 0'
        bat 'docker rm springboot-container || exit /b 0'

        bat '''
        docker run -d ^
          -p 8081:8080 ^
          --name springboot-container ^
          springboot-app:latest
        '''
    }
}
		
		
		stage('Verify Docker') {
    steps {
        bat 'where docker'
        bat 'docker --version'
        bat 'docker info'
    }
}

    }

    // 5. Execute after pipeline completion
    post {

        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
