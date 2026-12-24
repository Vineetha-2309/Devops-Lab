pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER', defaultValue: 'user21', description: 'Your lab username (e.g., user21)')
        string(name: 'APP_PORT', defaultValue: '8080', description: 'Your assigned app port')
    }

    environment {
        PROJECT_KEY = "sre-lab-${params.OWNER}"
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
        GATE_OK = 'false'
    }

    stages {
        // A2: Run unit tests with coverage and write coverage.xml
        stage('Test') {
            steps {
                dir('lab-exam') {
                    sh '''
                        python3 -m venv .venv
                        . .venv/bin/activate
                        pip install -r requirements.txt coverage pytest || true
                        coverage run -m unittest discover -p "test_*.py"
                        coverage xml -o coverage.xml
                        coverage report
                    '''
                }
            }
        }

        // A3: Create tarball and its .sha256 checksum
        stage('Package') {
            steps {
                dir('lab-exam') {
                    sh '''
                        tar -czf "${TARBALL}" app.py requirements.txt Dockerfile
                        sha256sum "${TARBALL}" > "${SHA_FILE}"
                        cat "${SHA_FILE}"
                    '''
                }
            }
        }

        // B1: Analyse code in SonarQube with coverage.xml imported
        stage('SonarQube Analysis') {
            steps {
                dir('lab-exam') {
                    withCredentials([string(credentialsId: 'user21-sonar-token', variable: 'SONAR_TOKEN')]) {
                        withSonarQubeEnv('SonarQube') {
                            sh '''
                                sonar-scanner \
                                  -Dsonar.projectKey="${PROJECT_KEY}" \
                                  -Dsonar.projectName="${PROJECT_KEY}" \
                                  -Dsonar.sources=app.py\
                                  -Dsonar.tests=test_app.py\
                                  -Dsonar.python.coverage.reportPaths=coverage.xml \
                                  -Dsonar.token="${SONAR_TOKEN}"
                            '''
                        }
                    }
                }
            }
        }

        // B2 & B3: Wait for Quality Gate, print status & coverage, mark UNSTABLE if failed
        stage('Quality Gate') {
            steps {
                script {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        withSonarQubeEnv('SonarQube') {
                            def gateStatus = ''
                            timeout(time: 5, unit: 'MINUTES') {
                                waitUntil {
                                    def resp = sh(
                                        script: """
                                            curl -sf -u "\${SONAR_TOKEN}:" \
                                            "\${SONAR_HOST_URL}/api/qualitygates/project_status?projectKey=${PROJECT_KEY}"
                                        """,
                                        returnStdout: true
                                    ).trim()
                                    def json = readJSON text: resp
                                    gateStatus = json.projectStatus.status
                                    return (gateStatus != 'NONE' && gateStatus != 'PENDING')
                                }
                            }

                            def covResp = sh(
                                script: """
                                    curl -sf -u "\${SONAR_TOKEN}:" \
                                    "\${SONAR_HOST_URL}/api/measures/component?component=${PROJECT_KEY}&metricKeys=coverage"
                                """,
                                returnStdout: true
                            ).trim()
                            def covJson = readJSON text: covResp
                            def covVal = covJson.component.measures ? covJson.component.measures[0].value : 'N/A'

                            echo "Quality Gate Status: ${gateStatus}"
                            echo "Overall Coverage: ${covVal}%"

                            if (gateStatus == 'OK') {
                                env.GATE_OK = 'true'
                            } else {
                                env.GATE_OK = 'false'
                                echo "QUALITY GATE FAILED (${gateStatus}): Build will NOT be promoted to release."
                                currentBuild.result = 'UNSTABLE'
                            }
                        }
                    }
                }
            }
        }
    }
}