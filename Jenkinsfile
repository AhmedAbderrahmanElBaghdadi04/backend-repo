pipeline {
    agent any

    environment {
        IMAGE_NAME = 'localhost:5000/backend'          // remplacer par <votre_user_dockerhub>/backend
    }

    stages {

        stage('Prepare') {
            steps {
                script {
                    // Tag unique par build : release-<numéro de build>-<commit court>
                    env.IMAGE_TAG = "release-${env.BUILD_NUMBER}-${env.GIT_COMMIT ? env.GIT_COMMIT.take(7) : 'local'}"
                }
            }
        }

        stage('Build & Security Scan') {
            steps {
                dir('maven') {
                    echo 'Building Maven project'
                    sh 'mvn clean verify'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image ${IMAGE_NAME}:${IMAGE_TAG}"
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        // stage('Login Docker Hub') {
        //     steps {
        //         withCredentials([usernamePassword(
        //             credentialsId: 'dockerhub-creds',
        //             usernameVariable: 'DOCKER_USER',
        //             passwordVariable: 'DOCKER_PASS'
        //         )]) {
        //             echo 'Logging in to Docker Hub'
        //             sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
        //         }
        //     }
        // }

        stage('Push Docker Image') {
            steps {
                echo "Pushing Docker image ${IMAGE_NAME}:${IMAGE_TAG}"
                sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"

                // Tag latest uniquement pour main ou release
                script {
                    if (env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'release') {
                        sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning workspace...'
            sh 'docker logout || true'
            deleteDir()
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
