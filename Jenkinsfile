pipeline {
    agent any

    environment {
        // One version per build. The same number names the Artifactory path and
        // is passed to the Ansible deploy job, so every environment gets this exact build.
        APP_VERSION  = "${BUILD_NUMBER}"
        ARTIFACT_ZIP = "php-todo-${BUILD_NUMBER}.zip"
    }

    stages {
        stage('Initial cleanup') {
            steps {
                deleteDir()
            }
        }

        // Build the branch that triggered the run (feature, develop, release, hotfix or main).
        // The previous hard-coded `branch: 'main'` made every build test main.
        stage('Checkout SCM') {
            steps {
                checkout scm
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
                    // cp, not mv: .env.sample must stay in the workspace so the
                    // deployed artifact still contains it for the Ansible playbook.
                    sh 'cp .env.sample .env'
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
                sh 'apt-get update && apt-get install -y git unzip libzip-dev $PHPIZE_DEPS'
                sh 'docker-php-ext-install zip pdo_mysql'
                // PHPUnit needs a coverage driver. Xdebug 2.9.x is the last series that supports PHP 7.4.
                sh 'pecl install xdebug-2.9.8 && docker-php-ext-enable xdebug'
                // phpunit.xml writes clover.xml (coverage) and junit.xml (test results) here.
                sh 'mkdir -p build/logs build/coverage'
                sh './vendor/bin/phpunit'
                stash name: 'reports', includes: 'build/logs/**'
                sh 'chown -R 103:105 .'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'build/logs/junit.xml'
                }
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
                // PHPLOC measures code size and structure only. It is NOT test coverage,
                // which comes from clover.xml in the unit test stage.
                sh 'phploc app/ --log-csv build/logs/phploc.csv'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'build/logs/phploc.csv, build/logs/clover.xml, build/logs/junit.xml', allowEmptyArchive: true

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
            when { branch pattern: "^(develop|hotfix|release|main).*", comparator: "REGEXP" }
            environment { scannerHome = tool 'SonarQube Scanner' }
            steps {
                // Restore the coverage and test reports from the test stage
                unstash 'reports'

                // Rewrite the @2 workspace paths so SonarQube can match the files
                sh 'sed -i "s|/var/lib/jenkins/workspace/todo-pipeline_main@2|/var/lib/jenkins/workspace/todo-pipeline_main|g" build/logs/clover.xml'
                sh 'grep -m3 "<file name" build/logs/clover.xml'

                // withSonarQubeEnv supplies the server URL and token configured in Jenkins.
                withSonarQubeEnv('SonarQubeServer') {
                    sh "${scannerHome}/bin/sonar-scanner -Dproject.settings=sonar-project.properties"
                }
            }
        }

        stage('Quality Gate') {
            when { branch pattern: "^(develop|hotfix|release|main).*", comparator: "REGEXP" }
            steps {
                // SonarQube reports the result back to Jenkins through the webhook.
                // The old 1-minute limit was too short for that callback, so it is now 5.
                // If the webhook never arrives, the build fails here instead of hanging.
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Release Bundle') {
            agent {
                docker {
                    image 'php:7.4-cli'
                    args '-u root --network host'
                }
            }
            steps {
                sh 'sed -i "s/deb.debian.org/archive.debian.org/g; s/security.debian.org/archive.debian.org/g; /buster-updates/d" /etc/apt/sources.list'
                sh 'apt-get update && apt-get install -y git unzip zip libzip-dev'
                sh 'curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer'
                // Production-only vendor files, so servers do not need Composer.
                sh 'composer install --no-dev --optimize-autoloader --no-interaction --prefer-dist'
                // Zip relative paths (not ${WORKSPACE}/*). Leave out secrets and runtime or test files.
                sh 'zip -qr "${ARTIFACT_ZIP}" . -x ".git/*" ".env" "build/*" "tests/*" "storage/*" "bootstrap/cache/*.php" "*.zip" ".idea/*" ".vscode/*" "node_modules/*"'
                stash name: 'bundle', includes: "${env.ARTIFACT_ZIP}"
            }
        }

        stage('Upload Artifact to Artifactory') {
            steps {
                unstash 'bundle'
                script {
                    if (!fileExists(env.ARTIFACT_ZIP)) {
                        error "Bundle ${env.ARTIFACT_ZIP} was not restored from the bundle stage"
                    }
                    def server = Artifactory.server 'Artifactory-Server'
                    def uploadSpec = """{
                    "files": [
                    {
                    "pattern": "${env.ARTIFACT_ZIP}",
                    "target": "example-repo-local/php-todo/${env.APP_VERSION}/",
                    "props": "type=zip;status=ready;build.number=${env.BUILD_NUMBER}"
                    }
                    ]
                    }"""
                    server.upload spec: uploadSpec, failNoOp: true
                }
            }
        }

        stage('Deploy to Dev Environment') {
            steps {
                build job: 'ansible-job',
                    parameters: [
                        string(name: 'inventory', value: 'dev'),
                        string(name: 'APP_VERSION', value: "${APP_VERSION}")
                    ],
                    propagate: true, wait: true
            }
        }

        stage('Deploy to Staging') {
            when { branch pattern: 'release.*', comparator: 'REGEXP' }
            steps {
                build job: 'ansible-job',
                    parameters: [
                        string(name: 'inventory', value: 'staging'),
                        string(name: 'APP_VERSION', value: "${APP_VERSION}")
                    ],
                    propagate: true, wait: true
            }
        }

        // Production is NOT deployed from this pipeline. A main build makes a new artifact that
        // no staging test has seen. Promote the build that passed staging instead: run the
        // ansible-job with inventory=prod and APP_VERSION=<that build number>. The job still
        // requires manual approval before prod changes.
    }
}
