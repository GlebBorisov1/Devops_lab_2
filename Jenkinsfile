// ЛР 4: CI/CD-пайплайн развёртывания микросервисов frontend и backend.
// Обе стадии вызывают Ansible-проект из ЛР 3 (каталог ansible/):
//   1) Подготовка окружения - тег deploy: Docker и репозитории;
//   2) Запуск приложений    - тег start: docker compose up на ноде.
pipeline {
    agent any
    options {
        ansiColor('xterm')
        disableConcurrentBuilds()
    }
    parameters {
        string(name: 'BACKEND_VERSION', defaultValue: 'v2.3',
               description: 'Тег репозитория backend')
        string(name: 'FRONTEND_VERSION', defaultValue: 'v2.3',
               description: 'Тег репозитория frontend')
    }
    environment {
        ANSIBLE_FORCE_COLOR = 'true'
    }
    stages {
        stage('Подготовка окружения') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'node-ssh',
                        tags: 'deploy',
                        colorized: true,
                        disableHostKeyChecking: true,
                        extraVars: [
                            backend_version : params.BACKEND_VERSION,
                            frontend_version: params.FRONTEND_VERSION
                        ]
                    )
                }
            }
        }
        stage('Запуск приложений') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'node-ssh',
                        tags: 'start',
                        colorized: true,
                        disableHostKeyChecking: true,
                        extraVars: [
                            backend_version : params.BACKEND_VERSION,
                            frontend_version: params.FRONTEND_VERSION
                        ]
                    )
                }
            }
        }
    }
    post {
        success {
            echo "Готово: backend ${params.BACKEND_VERSION}, " +
                 "frontend ${params.FRONTEND_VERSION} запущены на ноде"
        }
    }
}
