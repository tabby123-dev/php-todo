pipeline {
    agent any

    stages {

        stage("Initial cleanup") {
            steps {
                dir("${WORKSPACE}") {
                    deleteDir()
                }
            }
        }

        stage('Checkout SCM') {
            steps {
                git branch: 'main', url: 'https://github.com/tabby123-dev/php-todo.git'
            }
        }

        stage('Prepare Dependencies') {
            agent {
                docker {
                    image 'php:7.4-cli'
                    args '-u root --network host'
                }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'DB_PASSWORD',
                                                usernameVariable: 'DB_USER',
                                                passwordVariable: 'DB_PASS')]) {
                    sh 'sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=${DB_PASS}|" .env.sample'
                    sh 'sed -i "s|^DB_USERNAME=.*|DB_USERNAME=${DB_USER}|" .env.sample'
                    sh 'mv .env.sample .env'
                    sh 'composer install'
                    sh 'php artisan migrate'
                    sh 'php artisan db:seed'
                    sh 'php artisan key:generate'
                }
            }
        }
    }
}