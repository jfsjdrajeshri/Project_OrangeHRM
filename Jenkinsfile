pipeline {
    agent any

    tools {
 main
        jdk 'JDK21'
        maven 'Maven3'
    }

    parameters {
        choice(
            name: 'SUITE_XML',
            choices: ['smoke.xml', 'regression.xml', 'cross-browser.xml', 'testng.xml'],
            description: 'TestNG suite XML to execute'
        )
        choice(
            name: 'BROWSER',
            choices: ['', 'chromium', 'firefox', 'webkit'],
            description: 'Optional browser override (leave blank to use suite XML)'
        )
        booleanParam(
            name: 'HEADLESS',
            defaultValue: true,
            description: 'Run browsers in headless mode'
        )
        booleanParam(
            name: 'INSTALL_BROWSERS',
            defaultValue: true,
            description: 'Install Playwright browser binaries before tests'
        )
    }

    options {
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                script {
                    def cmd = 'mvn -B clean test-compile'
                    if (isUnix()) { sh cmd } else { bat cmd }
                }
            }
        }

        stage('Install Playwright Browsers') {
            when { expression { params.INSTALL_BROWSERS } }
            steps {
                script {
                    // On Linux CI agents missing OS libraries, change install to "install --with-deps"
                    def cmd = 'mvn -B exec:java -e -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args=install'
                    if (isUnix()) { sh cmd } else { bat cmd }
                }
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def browserFlag = params.BROWSER ? " -Dbrowser=${params.BROWSER}" : ''
                    def cmd = "mvn -B test -DsuiteXmlFile=${params.SUITE_XML} -Dheadless=${params.HEADLESS}${browserFlag}"
                    if (isUnix()) { sh cmd } else { bat cmd }
                }

        maven 'MVN_HOME'
    }

    stages {
        stage('Build & Test') {
            steps {
                bat 'mvn clean test -DsuiteXmlFile=testng.xml'
 main
            }
        }
    }

    post {
        always {
 main
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/junitreports/*.xml'

            // ExtentReportManager generates timestamped files; copy the latest to a fixed name for HTML Publisher
            script {
                if (isUnix()) {
                    sh 'latest=$(ls -t reports/ExtentReport_*.html 2>/dev/null | head -n 1 || true); if [ -n "$latest" ]; then cp "$latest" reports/ExtentReport.html; fi'
                } else {
                    bat 'powershell -NoProfile -Command "$f = Get-ChildItem reports\\ExtentReport_*.html -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1; if ($f) { Copy-Item $f.FullName reports\\ExtentReport.html -Force }"'
                }
            }

            publishHTML(target: [
                allowMissing: true,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'reports',
                reportFiles: 'ExtentReport.html',
                reportName: 'Extent Report'
            ])

            archiveArtifacts artifacts: 'reports/**/*.html, screenshots/**/*.png, target/surefire-reports/**/*', allowEmptyArchive: true
        }
    }
}

            testNG(
                reportFilenamePattern: '**/testng-results.xml',
                showFailedBuilds: true
            )
            archiveArtifacts artifacts: '**/surefire-reports/**, **/test-output/**', allowEmptyArchive: true
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed. Check TestNG Results or Console Output.'
        }
    }
}
 main
