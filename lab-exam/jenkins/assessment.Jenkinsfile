pipeline {
    agent { label 'linux-lab' }
 
    parameters {
        string(name: 'OWNER', defaultValue: 'userN', description: 'Your lab username (e.g., user5)')
        string(name: 'APP_PORT', defaultValue: '8080', description: 'Your assigned app port')
    }
 
    environment {
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
    }
 
    stages {
        // A2: Run unit tests with coverage and write coverage.xml
        stage('Test') {
            steps {
                dir('lab-exam'){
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
                dir('lab-exam'){
                sh '''
                    tar -czf "${TARBALL}" app.py requirements.txt Dockerfile
                    sha256sum "${TARBALL}" > "${SHA_FILE}"
                    cat "${SHA_FILE}"
                '''
                }
            }
        }
        pipeline {
    agent { label 'linux-lab' }
 
    parameters {
        string(name: 'OWNER', defaultValue: 'userN', description: 'Your lab username (e.g., user5)')
        string(name: 'APP_PORT', defaultValue: '8080', description: 'Your assigned app port')
    }
 
    environment {
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
    }
 
    stages {
        // A2: Run unit tests with coverage and write coverage.xml
        stage('Test') {
            steps {
                dir('lab-exam'){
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
                dir('lab-exam'){
                sh '''
                    tar -czf "${TARBALL}" app.py requirements.txt Dockerfile
                    sha256sum "${TARBALL}" > "${SHA_FILE}"
                    cat "${SHA_FILE}"
                '''
                }
            }
        }
    }
    stage('SonarQube Analysis') {
steps {
withCredentials([
string(
credentialsId: 'sonar-token',
variable: 'SONAR_TOKEN'
)
]) {
withSonarQubeEnv('SonarQube') {
sh """
sonar-scanner \
-Dsonar.projectKey=sre-lab-${OWNER} \
-Dsonar.projectName=sre-lab-${OWNER} \
-Dsonar.sources=. \
-Dsonar.python.coverage.reportPaths=coverage.xml \
-Dsonar.token=${SONAR_TOKEN}
"""
}
}
}
}
}

    }
}
