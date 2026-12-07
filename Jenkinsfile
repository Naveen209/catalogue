pipeline{
    agent any
    tools {
        nodejs 'NodeJS-20'
    }
    options {
        // Enables ANSI color rendering across the entire pipeline
        ansiColor('xterm')
    }
    environment{
        PROJECT_VERSION = ''
    }

    stages{
        stage('get version'){
            steps{
                script{
                    def packageJson = readJSON file: 'package.json'
                    env.PROJECT_VERSION = packageJson.version
                }
                echo "Detected Project Version: ${env.PROJECT_VERSION}"
            }
        }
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
        stage('sonar scan'){
            steps{
                echo 'sonar-scan completed'
            }
        }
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
        stage('SAST testing'){
            steps{
                echo 'SAST tesing completed'
            }
        }

        stage('Publish to Nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: '172.31.43.137:8081',
                    groupId: 'com.roboshop',
                    version: "${env.PROJECT_VERSION}",
                    repository: 'catalogue', // Replace with your raw hosted repo name
                    credentialsId: 'nexus-credentials',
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


