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
        stage('Build artifact'){
            steps{
                sh '''
                    ls -ltr
                    rm -f catalogue.zip
                    zip -r catalogue.zip . \
                      -x "node_modules/*" \
                      -x ".git/*" \
                      -x ".gitignore" \
                      -x "Jenkinsfile*" \
                      -x "sonar-project.properties" \
                      -x "*.zip"
                '''
            }

        }
    
            
        
    }
}


