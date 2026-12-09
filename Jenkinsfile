pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS_ID = 'docker-cred'
        DOCKER_IMAGE = 'sanjusabu29/maker'
        SONAR_SERVER_NAME = 'sonarqube_env'
        SONAR_SCANNER_TOOL = 'sonar-scanner'
        GIT_CREDENTIALS_ID = 'github-cred'
        MANIFEST_REPO = 'https://github.com/sanjusabu029/maker.git'
        MANIFEST_BRANCH = 'main'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo "Source code ready"
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool "${SONAR_SCANNER_TOOL}"

                    withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=maker-key \
                            -Dsonar.projectName=maker-project \
                            -Dsonar.sources=.
                        """
                    }
                }
            }
        }

        stage('Build & Post Docker Image') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS_ID}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh """
                            echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin

                            docker build \
                            -t ${DOCKER_IMAGE}:${env.BUILD_NUMBER} \
                            -t ${DOCKER_IMAGE}:latest \
                            -f Dockerfile .

                            docker push ${DOCKER_IMAGE}:${env.BUILD_NUMBER}

                            docker push ${DOCKER_IMAGE}:latest
                        """
                    }
                }
            }
        }

stage('Update Manifest Repo') {
    steps {
        dir('manifest-workspace') {

            deleteDir()

            checkout([
                $class: 'GitSCM',
                branches: [[name: '*/main']],
                userRemoteConfigs: [[
                    url: "${MANIFEST_REPO}",
                    credentialsId: "${GIT_CREDENTIALS_ID}"
                ]]
            ])

            withCredentials([
                usernamePassword(
                    credentialsId: 'github-cred',
                    usernameVariable: 'GH_USER',
                    passwordVariable: 'GH_TOKEN'
                )
            ]) {

                sh """
                    set -e

                    echo "Checking manifest repository"
                    pwd
                    ls -la
                    ls -la manifests/

                    git remote set-url origin https://\${GH_USER}:\${GH_TOKEN}@github.com/sanjusabu029/maker.git

                    echo "Updating Docker image tag"

                    sed -i 's|image:.*|image: ${DOCKER_IMAGE}:${env.BUILD_NUMBER}|' manifests/deployment.yaml

                    echo "Updated deployment:"
                    grep 'image:' manifests/deployment.yaml

                    git config user.name "sanjusabu029"
                    git config user.email "sanjusabu029@gmail.com"

                    git add manifests/deployment.yaml

                    git commit -m "Update maker image to ${env.BUILD_NUMBER} [skip ci]" || echo "No changes to commit"

                     git push origin HEAD:main

                    echo "Manifest repository updated successfully!"
                """
            }
        }
    }
}

    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please review the stage logs.'
        }
    }
}
