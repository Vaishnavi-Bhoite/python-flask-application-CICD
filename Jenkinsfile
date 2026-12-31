pipeline {
    agent any

    environment {
        IMAGE_NAME = 'flask-task-manager'
        CONTAINER_NAME = 'flask-task-manager'
        REMOTE_DIR = '/opt/docker'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Vaishnavi-Bhoite/python-flask-application-CICD.git'
            }
        }

        stage('Transfer Files') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '**/*',
                                    excludes: '.git/**,.venv/**,venv/**',
                                    remoteDirectory: '.',
                                    removePrefix: ''
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

        stage('Run Tests') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '',
                                    execCommand: """
                                        cd ${REMOTE_DIR} &&
                                        docker build -t flask-test . &&
                                        docker run --rm flask-test pytest -q
                                    """
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

        stage('Docker Build') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '',
                                    execCommand: """
                                        cd ${REMOTE_DIR} &&
                                        docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                                    """
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASSWORD'
                    )
                ]) {
                    sshPublisher(
                        publishers: [
                            sshPublisherDesc(
                                configName: 'server',
                                transfers: [
                                    sshTransfer(
                                        sourceFiles: '',
                                        execCommand: """
                                            cd ${REMOTE_DIR} &&
                                            echo '${DH_PASSWORD}' | docker login -u '${DH_USER}' --password-stdin &&
                                            docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${DH_USER}/${IMAGE_NAME}:${BUILD_NUMBER} &&
                                            docker push ${DH_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
                                        """
                                    )
                                ],
                                verbose: true
                            )
                        ]
                    )
                }
            }
        }

        stage('Deploy') {
            steps {
                 withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASSWORD'
                    )
                ]){
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '',
                                    execCommand: """
                                        docker pull ${DH_USER}/${IMAGE_NAME}:${BUILD_NUMBER} &&
                                        (docker stop ${CONTAINER_NAME} || true) &&
                                        (docker rm ${CONTAINER_NAME} || true) &&
                                        docker run -d \
                                            --name ${CONTAINER_NAME} \
                                            -p 5000:5000 \
                                            ${DH_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
                                    """
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }
    }
    }
}
