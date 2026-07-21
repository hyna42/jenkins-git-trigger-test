pipeline{
    agent any
    stages {
        stage('clone') {
            steps {
                sh "rm -rf *"
                sh "git clone https://github.com/hyna42/jenkins-git-trigger-test.git"
            }
        }
        
         stage('build') {
            steps {
                sh "cd jenkins-git-trigger-test/ && javac Main.java"
            }
        }
        
         stage('run') {
            steps {
                sh "cd jenkins-git-trigger-test/ && java Main"
            }
        }
    }
}
