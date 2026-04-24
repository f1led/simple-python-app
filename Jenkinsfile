pipeline {
    agent any

    // 1. Параметризация: возможность выбора среды развертывания
    parameters {
        string(name: 'STUDENT_NAME', defaultValue: 'Иванов Иван', description: 'ФИО студента')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'], description: 'Среда')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Запускать тесты')
    }

    environment {
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_IMAGE = "f1led/student-app:${BUILD_NUMBER}"
        CONTAINER_NAME = "student-app-${ENVIRONMENT}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Клонирование репозитория...'
                checkout scm
            }
        }

        stage('Tests') {
            when {
                expression { params.RUN_TESTS }
            }
            stages {
                stage('Unit & Integration Tests') {
                    steps {
                        echo 'Настройка окружения и запуск тестов...'
                        sh '''
                        python3 -m venv venv
                        . venv/bin/activate
                        pip install --upgrade pip
                        pip install -r requirements.txt
                        python -m unittest test_app.py -v
                        '''
                    }
                }
            }
        }

        stage('Build and Push') {
            stages {
                stage('Build Docker Image') {
                    steps {
                        echo 'Сборка Docker образа...'
                        script {
                            docker.build("${DOCKER_IMAGE}")
                        }
                    }
                }
                stage('Push to Registry') {
                    steps {
                        echo 'Публикация образа в Docker Hub...'
                        script {
                            docker.withRegistry('', 'docker-hub-credentials') {
                                docker.image("${DOCKER_IMAGE}").push()
                                docker.image("${DOCKER_IMAGE}").push('latest')
                            }
                        }
                    }
                }
            }
        }

        stage('Deploy to Dev') {
            when {
                expression { params.ENVIRONMENT == 'dev' }
            }
            steps {
                echo 'Развертывание в DEV среде...'
                script {
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    sh "docker run -d --name ${CONTAINER_NAME} -p 8081:5000 -e STUDENT_NAME='${params.STUDENT_NAME}' ${DOCKER_IMAGE}"
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                expression { params.ENVIRONMENT == 'staging' }
            }
            steps {
                echo 'Развертывание в STAGING среде...'
                script {
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    sh "docker run -d --name ${CONTAINER_NAME} -p 8082:5000 -e STUDENT_NAME='${params.STUDENT_NAME}' ${DOCKER_IMAGE}"
                }
            }
        }

        // 2. Условные этапы: для production требуется подтверждение
        stage('Approve Production') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                input(
                    message: 'Подтвердите развертывание в PRODUCTION?',
                    ok: 'Да, развернуть',
                    parameters: [
                        string(name: 'PRODUCTION_VERSION', defaultValue: "v1.0.${BUILD_NUMBER}", description: 'Версия релиза')
                    ]
                )
                echo "Развертывание в PRODUCTION одобрено"
            }
        }

        stage('Deploy to Production') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                echo 'Развертывание в PRODUCTION среде...'
                script {
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    sh "docker run -d --name ${CONTAINER_NAME} -p 80:5000 -e STUDENT_NAME='${params.STUDENT_NAME}' ${DOCKER_IMAGE}"
                }
            }
        }

        // 3. Тегирование версий: создание Git-тегов для релизных версий
        stage('Tag Release Version') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                echo 'Создание и отправка Git-тега...'
                script {
                    withCredentials([usernamePassword(credentialsId: 'github-credentials', passwordVariable: 'GIT_PASSWORD', usernameVariable: 'GIT_USERNAME')]) {
                        sh """
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins CI"
                        git tag -a v1.0.${BUILD_NUMBER} -m "Release v1.0.${BUILD_NUMBER}"
                        git push https://${GIT_USERNAME}:${GIT_PASSWORD}@github.com/f1led/simple-python-app.git v1.0.${BUILD_NUMBER}
                        """
                    }
                }
            }
        }
    }

    // 4. Отправка уведомлений о результатах сборки
    post {
        always {
            echo 'Очистка рабочего пространства...'
            cleanWs()
        }
        success {
            script {
                echo "Pipeline успешно выполнен для ${params.ENVIRONMENT}"
            }
        }
        failure {
            emailext(
                to: 'admin@example.com',
                subject: "Pipeline failed: ${env.JOB_NAME} ${env.BUILD_NUMBER}",
                body: "Pipeline failed. Check console output at ${env.BUILD_URL}"
            )
        }
    }
}
