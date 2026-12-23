pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'maguette870'
        IMAGE = "${DOCKERHUB_USER}/senecompte"
    }

    stages {
        stage('Build') {
            steps {
                sh './mvnw -B clean compile'
            }
        }

        stage('Qualité') {
            parallel {
                stage('Tests unitaires') {
                    steps {
                        sh './mvnw -B test'
                    }
                    post {
                        always {
                            junit testResults: 'target/surefire-reports/*.xml',
                                  allowEmptyResults: true
                        }
                    }
                }
                stage('Checkstyle') {
                    steps {
//                        sh './mvnw -B checkstyle:check'
                        echo 'Checkstyle skipped for this project'
                    }
                }
            }
        }

        stage('Package') {
            steps {
                sh './mvnw -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Image Docker') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
                sh 'docker images $IMAGE'
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$BUILD_NUMBER
                        docker push $IMAGE:latest
                    '''
                }
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
        success { echo "Image publiée : ${IMAGE}:${BUILD_NUMBER}" }
        failure { echo 'Échec : lire la première erreur dans la console' }
    }
}
