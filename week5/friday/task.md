# Week 5 - Friday : Jenkins Basics (Pipeline as Code)

## Task
Write a simple Jenkinsfile with build, test, and deploy stages.

## Solution
`Jenkinsfile`:
```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh 'docker build -t myapp:latest .'
                sh 'docker push myuser/myapp:latest'
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed - check logs.'
        }
    }
}
```

**Explanation:** Jenkins reads this `Jenkinsfile` from source control (Pipeline as Code). Each `stage` groups related steps; `when { branch 'main' }` restricts deployment to the main branch; `post` defines actions based on pipeline outcome.
