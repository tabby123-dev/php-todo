pipeline {
    agent { label  'linux-agent' }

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
        stage('Publish Analysis') {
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
                    archiveArtifacts artifacts: 'build/logs/phploc.csv', allowEmptyArchive: true

                    // 1. Size: lines of code 
                    plot csvFileName: 'phploc-size.csv',
                        group: 'phploc',
                        title: 'Size - Lines of Code',
                        style: 'line',
                        numBuilds: '100',
                        yaxis: 'Count',
                        csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'OFF', url: '']]

                    // 2. Structure: counts of files, namespaces, classes and methods
                    plot csvFileName: 'phploc-structure.csv',
                        group: 'phploc',
                        title: 'Structure - Counts',
                        style: 'line',
                        numBuilds: '100',
                        yaxis: 'Count',
                        csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                                    exclusionValues: 'Directories,Files,Namespaces,Interfaces,Traits,Classes,Methods,Functions,Constants',
                                    url: '']]

                    // 3. Complexity and averages
                    plot csvFileName: 'phploc-complexity.csv',
                        group: 'phploc',
                        title: 'Complexity and Averages',
                        style: 'line',
                        numBuilds: '100',
                        yaxis: 'Value',
                        csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                                    exclusionValues: 'Cyclomatic Complexity / Number of Methods,Cyclomatic Complexity / Number of Classes,Average Class Length,Average Method Length,Average Function Length (LLOC),Average Methods per Class',
                                    url: '']]

                    // 4. Testing: test classes and test methods
                    plot csvFileName: 'phploc-testing.csv',
                        group: 'phploc',
                        title: 'Testing',
                        style: 'line',
                        numBuilds: '100',
                        yaxis: 'Count',
                        csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                                    exclusionValues: 'Test Classes,Test Methods',
                                    url: '']]
                }
            }
        }
        stage('SonarQube Analysis') {
            //when { branch pattern: "^(develop|hotfix|release|main).*", comparator: "REGEXP"}
            environment {scannerHome = tool 'SonarQube Scanner'}
            steps {withSonarQubeEnv('SonarQubeServer') {
                sh "${scannerHome}/bin/sonar-scanner -Dproject.settings=sonar-project.properties"}
                //timeout(time: 1, unit: 'MINUTES') {
                   // waitForQualityGate abortPipeline: true
                //}
            }
        }
        stage('Package Artifact') {
            steps {
                sh 'zip -qr php-todo.zip ${WORKSPACE}/*'
            }
        }
        stage('Upload Artifact to Artifactory') {
            steps {
                script {
                    def server =Artifactory.server 'Artifactory-Server'
                    def uploadSpec ="""{
                       "files": [
                       {
                       "pattern": "php-todo.zip",
                       "target": "example-repo-local/php-todo",
                       "props": "type=zip;status=ready"
                       }
                       ]
                    }"""
                    server.upload spec: uploadSpec
                    
                }
            }

        }
        stage('Deploy to Dev Environment') {
            steps {
                build job: 'ansible-job', parameters: [[$class: 'StringParameterValue', name: 'inventory', value: 'dev']], propagate: true, wait: true
            }
        }
        stage('Deploy to Staging') {
            when { branch pattern: 'release.*', comparator: 'REGEXP' }
            steps { build job: 'ansible-job',
            parameters: [string(name: 'inventory', value: 'staging')]}
        }
        stage('Deploy to Production') {
            when { branch 'main' }
            steps {
                build job: 'ansible-job',
                    parameters: [string(name: 'inventory', value: 'prod')]
            }
        }
    }  
}
