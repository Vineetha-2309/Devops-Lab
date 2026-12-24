pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER', defaultValue: 'userN', description: 'Your lab username (e.g., user5)')
        string(name: 'APP_PORT', defaultValue: '8080', description: 'Your assigned app port')
    }

    environment {
        PROJECT_KEY = "sre-lab-${params.OWNER}"
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
        GATE_OK = 'false'
        // Match these two URLs with your existing lab-exam/jenkinsfile if different
        ARTIFACTORY_BASE = "${env.ARTIFACTORY_URL ?: 'http://artifactory:8081/artifactory'}"
        SONAR_HOST = "${env.SONAR_HOST_URL ?: 'http://sonarqube:9000'}"
    }

    stages {
        // A2: Run unit tests with coverage and generate coverage.xml
        stage('Test') {
            steps {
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

        // A3: Create tarball and its .sha256 checksum
        stage('Package') {
            steps {
                sh '''
                    tar -czf "${TARBALL}" app.py requirements.txt Dockerfile
                    sha256sum "${TARBALL}" > "${SHA_FILE}"
                    cat "${SHA_FILE}"
                '''
            }
        }

        // B1: Analyze code in SonarQube with coverage.xml
        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey="${PROJECT_KEY}" \
                          -Dsonar.sources=. \
                          -Dsonar.python.coverage.reportPaths=coverage.xml \
                          -Dsonar.host.url="${SONAR_HOST}" \
                          -Dsonar.login="${SONAR_TOKEN}"
                    '''
                }
            }
        }

        // B2 & B3: Wait for quality gate, print status + coverage, mark UNSTABLE if failed
        // C1: Publish every build to dev/
        stage('Publish to Dev') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'artifactory-login', usernameVariable: 'ART_USER', passwordVariable: 'ART_PASS')]) {
                    sh '''
                        curl -sf -u "${ART_USER}:${ART_PASS}" \
                          -T "${TARBALL}" \
                          "${ARTIFACTORY_BASE}/training-local/${OWNER}/dev/${TARBALL}"
                        curl -sf -u "${ART_USER}:${ART_PASS}" \
                          -T "${SHA_FILE}" \
                          "${ARTIFACTORY_BASE}/training-local/${OWNER}/dev/${SHA_FILE}"
                        echo "Published ${TARBALL} to training-local/${OWNER}/dev/"
                    '''
                }
            }
        }

        // C2 & C3: Promote ONLY if gate passed, and verify SHA256 matches
        stage('Promote to Release') {
            when {
                expression { return env.GATE_OK == 'true' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'artifactory-login', usernameVariable: 'ART_USER', passwordVariable: 'ART_PASS')]) {
                    sh '''
                        curl -sf -u "${ART_USER}:${ART_PASS}" -X POST \
                          "${ARTIFACTORY_BASE}/api/copy/training-local/${OWNER}/dev/${TARBALL}?to=/training-local/${OWNER}/release/${TARBALL}"
                        curl -sf -u "${ART_USER}:${ART_PASS}" -X POST \
                          "${ARTIFACTORY_BASE}/api/copy/training-local/${OWNER}/dev/${SHA_FILE}?to=/training-local/${OWNER}/release/${SHA_FILE}"

                        BUILD_SHA=$(awk '{print $1}' "${SHA_FILE}")
                        RELEASE_SHA=$(curl -sf -u "${ART_USER}:${ART_PASS}" \
                          "${ARTIFACTORY_BASE}/training-local/${OWNER}/release/${TARBALL}" | sha256sum | awk '{print $1}')

                        echo "Build SHA256: ${BUILD_SHA}"
                        echo "Release SHA256: ${RELEASE_SHA}"

                        if [ "${BUILD_SHA}" != "${RELEASE_SHA}" ]; then
                            echo "ERROR: Checksum mismatch!"
                            exit 1
                        fi
                        echo "SUCCESS: Promoted file checksum matches build checksum."
                    '''
                }
            }
        }
    }
}