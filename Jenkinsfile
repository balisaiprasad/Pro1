pipeline{
    agent any
    stages{
        stage('checkout the code from github'){
            steps{
                 git branch: 'main', url: 'https://github.com/balisaiprasad/Pro1/'
                 echo 'github url checkout'
            }
        }
        stage('codecompile with bali'){
            steps{
                echo 'starting compiling'
                sh 'mvn compile'
            }
        }
        stage('codetesting with bali'){
            steps{
                sh 'mvn test'
            }
        }
        stage('qa with bali'){
            steps{
                sh 'mvn checkstyle:checkstyle'
            }
        }
        stage('package with bali'){
            steps{
                sh 'mvn package'
            }
        }
        stage('run dockerfile'){
          steps{
               sh 'docker build -t myimg .'
           }
         }
        stage('port expose'){
            steps{
                sh 'docker run -dt -p 8091:8091 --name c000 myimg'
            }
        }   
    }
}
