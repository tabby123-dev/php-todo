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
        }
        stage('Plot code Coverage Report') {
            steps{

            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'build/logs/phploc.csv', allowEmptyArchive: true
            // Size: lines of code
            plot csvFileName: 'phploc-size.csv',
                group: 'phploc',
                title: 'Size - Lines of Code',
                style: 'line',
                numBuilds: '100',
                yaxis: 'Lines of Code',
                csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                            exclusionValues: 'Directories,Files,Namespaces,Interfaces,Traits,Classes,Abstract Classes,Concrete Classes,Final Classes,Non-Final Classes,Methods,Non-Static Methods,Static Methods,Public Methods,Non-Public Methods,Protected Methods,Private Methods,Functions,Named Functions,Anonymous Functions,Constants,Global Constants,Class Constants,Public Class Constants,Non-Public Class Constants,Attribute Accesses,Non-Static Attribute Accesses,Static Attribute Accesses,Method Calls,Non-Static Method Calls,Static Method Calls,Global Accesses,Global Variable Accesses,Super-Global Variable Accesses,Global Constant Accesses,Test Classes,Test Methods,Cyclomatic Complexity / Lines of Code,Cyclomatic Complexity / Number of Classes,Cyclomatic Complexity / Number of Methods,Classes Length (LLOC),Functions Length (LLOC),Average Function Length (LLOC),Average Class Length,Average Method Length,Average Methods per Class',
                            url: '']]

            // Structure: counts of files, classes and methods
            plot csvFileName: 'phploc-structure.csv',
                group: 'phploc',
                title: 'Structure - Counts',
                style: 'line',
                numBuilds: '100',
                yaxis: 'Count',
                csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                            exclusionValues: 'Lines of Code (LOC),Cyclomatic Complexity / Lines of Code,Comment Lines of Code (CLOC),Non-Comment Lines of Code (NCLOC),Logical Lines of Code (LLOC),LLOC outside functions or classes,Classes Length (LLOC),Cyclomatic Complexity / Number of Classes,Cyclomatic Complexity / Number of Methods,Functions Length (LLOC),Average Function Length (LLOC),Average Class Length,Average Method Length,Average Methods per Class,Average Lines of Code,Non-Static Methods,Static Methods,Public Methods,Non-Public Methods,Protected Methods,Private Methods,Non-Static Attribute Accesses,Static Attribute Accesses,Non-Static Method Calls,Static Method Calls,Global Variable Accesses,Super-Global Variable Accesses,Global Constant Accesses,Attribute Accesses,Method Calls,Global Accesses,Test Methods,Test Classes',
                            url: '']]

            // Complexity: classes and methods by visibility, cyclomatic averages
            plot csvFileName: 'phploc-complexity.csv',
                group: 'phploc',
                title: 'Methods and Classes',
                style: 'line',
                numBuilds: '100',
                yaxis: 'Count',
                csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                            exclusionValues: 'Lines of Code (LOC),Cyclomatic Complexity / Lines of Code,Comment Lines of Code (CLOC),Non-Comment Lines of Code (NCLOC),Logical Lines of Code (LLOC),LLOC outside functions or classes,Directories,Files,Namespaces,Interfaces,Traits,Final Classes,Non-Final Classes,Classes Length (LLOC),Functions,Named Functions,Anonymous Functions,Functions Length (LLOC),Average Function Length (LLOC),Constants,Global Constants,Class Constants,Public Class Constants,Non-Public Class Constants,Attribute Accesses,Non-Static Attribute Accesses,Static Attribute Accesses,Method Calls,Non-Static Method Calls,Static Method Calls,Global Accesses,Global Variable Accesses,Super-Global Variable Accesses,Global Constant Accesses,Test Classes,Test Methods,Average Class Length,Average Method Length,Average Function Length (LLOC),Average Methods per Class,Cyclomatic Complexity / Number of Methods',
                            url: '']]

            // Testing: test classes and methods
            plot csvFileName: 'phploc-testing.csv',
             group: 'phploc',
             title: 'Testing',
             style: 'line',
             numBuilds: '100',
             yaxis: 'Count',
             csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                          exclusionValues: 'Lines of Code (LOC),Cyclomatic Complexity / Lines of Code,Comment Lines of Code (CLOC),Non-Comment Lines of Code (NCLOC),Logical Lines of Code (LLOC),LLOC outside functions or classes,Directories,Files,Namespaces,Interfaces,Traits,Classes,Abstract Classes,Concrete Classes,Final Classes,Non-Final Classes,Classes Length (LLOC),Methods,Non-Static Methods,Static Methods,Public Methods,Non-Public Methods,Protected Methods,Private Methods,Cyclomatic Complexity / Number of Classes,Cyclomatic Complexity / Number of Methods,Functions,Named Functions,Anonymous Functions,Functions Length (LLOC),Average Function Length (LLOC),Average Class Length,Average Method Length,Average Methods per Class,Constants,Global Constants,Class Constants,Public Class Constants,Non-Public Class Constants,Attribute Accesses,Non-Static Attribute Accesses,Static Attribute Accesses,Method Calls,Non-Static Method Calls,Static Method Calls,Global Accesses,Global Variable Accesses,Super-Global Variable Accesses,Global Constant Accesses',
                          url: '']]
        }
   }
}