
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

        stage("Build and Test") {
            steps {
                sh "mvn clean install"
            }
        }

        stage("Deploy to JFrog") {
            steps {
                configFileProvider([
                    configFile(
                        fileId: '72e86e8a-151b-49eb-8438-cd41a1e4d646',
                        variable: "MYSETTINGS"
                    )
                ]) {
                    sh 'mvn deploy -s "$MYSETTINGS"'
                }
            }
        }

        stage("Download Latest WAR") {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jfrog_pass',
                        usernameVariable: 'ART_USER',
                        passwordVariable: 'ART_PASS'
                    )
                ]) {
                    sh '''
                        set -e

                        BASE_URL="http://43.204.215.123:8081/artifactory/libs-snapshot-local/com/example/sample-webapp/1.2-SNAPSHOT"

                        curl -fsS -u "$ART_USER:$ART_PASS" \
                            "$BASE_URL/maven-metadata.xml" -o metadata.xml

                        TIMESTAMP=$(grep -oPm1 '(?<=<timestamp>)[^<]+' metadata.xml)
                        BUILD=$(grep -oPm1 '(?<=<buildNumber>)[^<]+' metadata.xml)

                        WAR="sample-webapp-1.2-$TIMESTAMP-$BUILD.war"

                        echo "Downloading latest WAR: $WAR"

                        curl -fsS -u "$ART_USER:$ART_PASS" \
                            "$BASE_URL/$WAR" -o /tmp/$WAR

                        echo "WAR downloaded successfully"
                    '''
                }
            }
        }

        stage("Deploy to Tomcat") {
            steps {
                sh '''
                    set -e

                    WAR=$(ls -t /tmp/sample-webapp-1.2-*.war | head -1)

                    echo "Stopping Tomcat..."

                    sudo /opt/tomcat/tomcat-11/bin/shutdown.sh || true

                    sleep 5

                    echo "Removing old WAR..."

                    sudo rm -f /opt/tomcat/tomcat-11/webapps/sample-webapp.war

                    sudo rm -rf /opt/tomcat/tomcat-11/webapps/sample-webapp

                    echo "Copying latest WAR..."

                    sudo cp "$WAR" /opt/tomcat/tomcat-11/webapps/sample-webapp.war

                    echo "Starting Tomcat..."

                    sudo /opt/tomcat/tomcat-11/bin/startup.sh

                    echo "Deployment completed successfully!"
                '''
            }
        }
    }

    post {
        success {
            echo "Application deployed successfully!"
        }

        failure {
            echo "Pipeline failed. Check Jenkins console."
        }
    }
}
