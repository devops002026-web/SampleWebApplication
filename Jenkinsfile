
pipeline {
    agent {
        label "Agent1"
    }

    stages {
        stage("Checkout") {
            steps {
                checkout([
                    $class: "GitSCM",
                    branches: [[name: "*/main"]],
                    userRemoteConfigs: [[
                        url: "https://github.com/devops002026-web/SampleWebApplication.git",
                        credentialsId: "github_token"
                    ]]
                ])
            }
        }

        stage("Build") {
            steps {
                echo "Building application"
                sh "mvn clean install"
            }
        }

        stage("Test") {
            steps {
                echo "Testing the application"
                sh "mvn test"
            }
        }

        stage("Deploy to JFROG") {
            steps {
                echo "Deploying the application"

                configFileProvider([
                    configFile(
                        fileId: '72e86e8a-151b-49eb-8438-cd41a1e4d646',
                        variable: "MYSETTINGS"
                    )
                ]) {
                    sh '''
                        echo "Using Maven settings file: $MYSETTINGS"

                        mvn deploy -s "$MYSETTINGS"

                        echo "Deployed successfully"
                    '''
                }
            }
        }
    }
}
