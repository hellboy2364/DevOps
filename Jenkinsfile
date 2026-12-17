pipeline {
    agent any

    options {
        timeout(time: 60, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                echo 'Установка Docker и Docker Compose, клонирование репозиториев на удалённую ноду'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        tags: 'deploy',
                        hostKeyChecking: false
                    )
                }
            }
        }

        stage('Запуск приложений') {
            steps {
                echo 'Запуск микросервисов через docker compose на удалённой ноде'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        tags: 'start',
                        hostKeyChecking: false
                    )
                }
            }
        }
    }

    post {
        success { echo 'Развёртывание выполнено успешно' }
        failure { echo 'Сборка завершилась с ошибкой, смотрите Console Output' }
    }
}
