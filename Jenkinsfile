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
                // Debian Buster (the base of php:7.4-cli) is end-of-life, so its
                // apt repositories have moved to the archive server.
                sh 'sed -i "s/deb.debian.org/archive.debian.org/g; s/security.debian.org/archive.debian.org/g; /buster-updates/d" /etc/apt/sources.list'
                sh 'apt-get update && apt-get install -y git unzip libzip-dev'
                sh 'docker-php-ext-install zip pdo_mysql'
                sh 'curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer'

                // Let root in the container use the Jenkins-owned workspace
                sh 'git config --global --add safe.directory "$WORKSPACE"'

                // Laravel needs these folders before composer install runs
                sh 'mkdir -p bootstrap/cache storage/framework/cache storage/framework/sessions storage/framework/views storage/logs'
                sh 'chmod -R 775 bootstrap/cache storage'

                withCredentials([usernamePassword(credentialsId: 'DB_PASSWORD',
                                                usernameVariable: 'DB_USER',
                                                passwordVariable: 'DB_PASS')]) {
                    sh 'mv .env.sample .env'
                    sh 'sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=${DB_PASS}|" .env'
                    sh 'sed -i "s|^DB_USERNAME=.*|DB_USERNAME=${DB_USER}|" .env'
                    sh 'composer install'
                    sh 'php artisan migrate'
                    sh 'php artisan db:seed'
                    sh 'php artisan key:generate'
                }
            }
        }
        stage('Execute Unit tests') {
            agent {
                docker {
                    image 'php:7.4-cli'
                    args '-u root --network host'
                }
            }
            steps {
                sh 'sed -i "s/deb.debian.org/archive.debian.org/g; s/security.debian.org/archive.debian.org/g; /buster-updates/d" /etc/apt/sources.list'
                sh 'apt-get update && apt-get install -y git unzip libzip-dev'
                sh 'docker-php-ext-install zip pdo_mysql'
                sh './vendor/bin/phpunit'
            }
        }
        stage('Code Analysis') {
            agent {
                docker {
                    image 'php:7.4-cli'
                    args '-u root --network host'
                }
            }
            steps {
                sh 'sed -i "s/deb.debian.org/archive.debian.org/g; s/security.debian.org/archive.debian.org/g; /buster-updates/d" /etc/apt/sources.list'
                sh 'apt-get update && apt-get install -y git unzip libzip-dev'
                sh 'docker-php-ext-install zip pdo_mysql'
                sh 'curl -L -o /usr/local/bin/phploc https://phar.phpunit.de/phploc.phar && chmod +x /usr/local/bin/phploc'
                sh 'mkdir -p build/logs'
                sh 'phploc app/ --log-csv build/logs/phploc.csv'
            }
            post {
                always {
                    sh 'ls -l build/logs/'
                    archiveArtifacts artifacts: 'build/logs/phploc.csv', allowEmptyArchive: true

                    plot csvFileName: 'phploc-size.csv',
                        group: 'phploc',
                        title: 'Size - Lines of Code',
                        style: 'line',
                        numBuilds: '100',
                        yaxis: 'Count',
                        csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'OFF', url: '']]
                }
            }
        }
    }
}
