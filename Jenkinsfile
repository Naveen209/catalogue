pipeline{
    agent{label 'Agent'}
    stages{
        stage('Install dependencies'){
            steps{
                sh 'npm install'
            }
        }
        stage('Unit testing'){
            steps{
                echo 'unit testing will be done here'
            }
        }
        // stage('sonar scan'){
        //     steps{
        //         sh 'sonar-scanner'
        //     }
        // }
        stage('Biuld artifact'){
            steps{
                sh 'ls -ltr'
            }

        }
    
            
        
    }
}


