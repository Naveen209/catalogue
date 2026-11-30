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

        stage('Publish to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: '172.31.42.70:8081',
                    groupId: 'com.roboshop',
                    version: '1.0.0',
                    repository: 'Catalogue', // Replace with your raw hosted repo name
                    credentialsId: 'nexus-auth',
                    artifacts: [
                        [
                            artifactId: 'catalogue',
                            classifier: '',
                            file: 'catalogue.zip',
                            type: 'zip'
                        ]
                    ]
                )
            }
        }
    
            
        
    }
}


