pipeline {
    agent any

    stages {
        stage('Jenkins Environment Check') {
            steps {
                echo 'ShopNow CI/CD Pipeline Started'
                sh 'whoami'
                sh 'pwd'
                sh 'uname -a'
            }
        }

        stage('DevOps Tools Check') {
            steps {
                echo 'Checking available DevOps tools'
                sh 'docker --version || true'
                sh 'git --version || true'
                sh 'terraform --version || true'
                sh 'ansible --version || true'
                sh 'kubectl version --client || true'
            }
        }
        stage('Trivy Availability Check') {
            steps {
                echo 'Checking Trivy security scanner availability'

                sh '''
                    if command -v trivy >/dev/null 2>&1; then
                        echo 'Trivy is installed'
                        trivy --version
                    else
                        echo 'Trivy is not installed on this Jenkins agent'
                    fi
                '''
            }
        }

        stage('Docker Access Check') {
            steps {
                echo 'Checking Docker daemon access'
                sh 'docker info'
            }
        }
stage('Docker Build Environment Check') {
    steps {
        echo 'Checking available disk space'

        sh 'df -h /'
        sh 'docker system df'

        echo 'Docker build environment inspection completed'
    }
}

        stage('Repository Checkout Verification') {
    steps {
        echo 'Verifying Jenkins SCM checkout'

        sh 'git rev-parse --short HEAD'
        sh 'test -f Jenkinsfile'
        sh 'test -f docker-compose.yml'

        echo 'Repository checkout verified successfully'
    }
}

        stage('Application Structure Check') {
            steps {
                echo 'Inspecting application structure'
                sh 'test -f frontend/package.json'
                sh 'test -f backend/package.json'
                sh 'test -f admin/package.json'
                sh 'test -f backend/server.js'
                echo 'All application source files found'
            }
        }

        stage('DevOps Configuration Check') {
            steps {
                echo 'Inspecting DevOps configuration'
                sh 'test -f docker-compose.yml'
                sh 'test -f docker/frontend/Dockerfile'
                sh 'test -f docker/backend/Dockerfile'
                sh 'test -f docker/admin/Dockerfile'
                sh 'test -f docker/frontend/default.conf'
                sh 'test -f docker/admin/default.conf'
                echo 'All DevOps configuration files found'
            }
        }

        stage('Docker Build Context Validation') {
            steps {
                echo 'Validating Docker build context files'

                // Frontend
                sh 'test -f frontend/package.json'
                sh 'test -f frontend/package-lock.json'
                sh 'test -d frontend/src'
                sh 'test -d frontend/public'
                sh 'test -f docker/frontend/Dockerfile'
                sh 'test -f docker/frontend/default.conf'
                echo 'Frontend build context validation successful'

                // Backend
                sh 'test -f backend/package.json'
                sh 'test -f backend/package-lock.json'
                sh 'test -f backend/server.js'
                sh 'test -f docker/backend/Dockerfile'
                echo 'Backend build context validation successful'

                // Admin
                sh 'test -f admin/package.json'
                sh 'test -f admin/package-lock.json'
                sh 'test -d admin/src'
                sh 'test -d admin/public'
                sh 'test -f docker/admin/Dockerfile'
                sh 'test -f docker/admin/default.conf'
                echo 'Admin build context validation successful'

                echo 'All Docker build contexts are ready'
            }
        }

        stage('Docker Build Context Preparation') {
            steps {
                echo 'Preparing frontend Docker build context'

                sh '''
                    set -eu

                    mkdir -p docker/frontend/build-context
                    cp frontend/package*.json docker/frontend/build-context/
                    cp -r frontend/src frontend/public docker/frontend/build-context/
                    cp docker/frontend/default.conf docker/frontend/build-context/

                    mkdir -p docker/admin/build-context
                    cp admin/package*.json docker/admin/build-context/
                    cp -r admin/src admin/public docker/admin/build-context/
                    cp docker/admin/default.conf docker/admin/build-context/

                    echo "Frontend and Admin build contexts prepared"
                '''

                echo 'Verifying frontend Docker build context'
                sh '''
                    set -eu
                    test -f docker/frontend/build-context/package.json
                    test -f docker/frontend/build-context/package-lock.json
                    test -d docker/frontend/build-context/src
                    test -d docker/frontend/build-context/public
                    test -f docker/frontend/build-context/default.conf
                    echo "Frontend build context verification successful"
                '''

                echo 'Verifying admin Docker build context'
                sh '''
                    set -eu
                    test -f docker/admin/build-context/package.json
                    test -f docker/admin/build-context/package-lock.json
                    test -d docker/admin/build-context/src
                    test -d docker/admin/build-context/public
                    test -f docker/admin/build-context/default.conf
                    echo "Admin build context verification successful"
                '''

                echo 'All Docker build contexts verified successfully'
            }
        }

        stage('Docker Backend Image Build') {
            steps {
                echo 'Building ShopNow backend Docker image'

                sh '''
                    set -eu

                    docker build \
                        -f docker/backend/Dockerfile \
                        -t shopnow-backend:ci-${BUILD_NUMBER} \
                        backend
                '''

                echo 'Backend Docker image build completed'
            }
        }

        stage('Docker Backend Image Verification') {
            steps {
                echo 'Verifying backend Docker image'

                sh '''
                    set -eu

                    docker image inspect shopnow-backend:ci-${BUILD_NUMBER} \
                        --format 'Image: {{.RepoTags}} | Size: {{.Size}} bytes'

                    echo 'Checking Docker resource usage'
                    docker system df

                    echo 'Checking available disk space'
                    df -h /
                '''
            }
        }

        stage('Docker Frontend Image Build') {
            steps {
                echo 'Building ShopNow frontend Docker image'

                sh '''
                    set -eu

                    docker build \
                        -f docker/frontend/Dockerfile \
                        -t shopnow-frontend:ci-${BUILD_NUMBER} \
                        docker/frontend/build-context
                '''

                echo 'Frontend Docker image build completed'
            }
        }

        stage('Docker Frontend Image Verification') {
            steps {
                echo 'Verifying frontend Docker image'

                sh '''
                    set -eu

                    docker image inspect shopnow-frontend:ci-${BUILD_NUMBER} \
                        --format 'Image: {{.RepoTags}} | Size: {{.Size}} bytes'

                    echo 'Checking Docker resource usage'
                    docker system df

                    echo 'Checking available disk space'
                    df -h /
                '''
            }
        }
        stage('Docker Admin Image Build') {
            steps {
                echo 'Building ShopNow admin Docker image'

                sh '''
                    set -eu

                    docker build \
                        -f docker/admin/Dockerfile \
                        -t shopnow-admin:ci-${BUILD_NUMBER} \
                        docker/admin/build-context
                '''

                echo 'Admin Docker image build completed'
            }
        }
        stage('Docker Admin Image Verification') {
            steps {
                echo 'Verifying admin Docker image'

                sh '''
                    set -eu

                    docker image inspect shopnow-admin:ci-${BUILD_NUMBER} \
                        --format 'Image: {{.RepoTags}} | Size: {{.Size}} bytes'

                    echo 'Checking Docker resource usage'
                    docker system df

                    echo 'Checking available disk space'
                    df -h /
                '''
            }
        }
        stage('Trivy Docker Image Security Scan') {
            steps {
                echo 'Scanning ShopNow Docker images for vulnerabilities'

                sh '''
                    set -eu

                    mkdir -p trivy-reports

                    echo "Scanning Backend Image"
                    trivy image \
                        --scanners vuln \
                        --format json \
                        --output trivy-reports/backend.json \
                        shopnow-backend:ci-${BUILD_NUMBER}

                    echo "Scanning Frontend Image"
                    trivy image \
                        --scanners vuln \
                        --format json \
                        --output trivy-reports/frontend.json \
                        shopnow-frontend:ci-${BUILD_NUMBER}

                    echo "Scanning Admin Image"
                    trivy image \
                        --scanners vuln \
                        --format json \
                        --output trivy-reports/admin.json \
                        shopnow-admin:ci-${BUILD_NUMBER}

                    echo "All image scans completed"
                    ls -lh trivy-reports/
                '''
            }
        }
        stage('Docker Hub Image Push') {
            steps {
                echo 'Publishing ShopNow images to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-shopnow-RI',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu
			trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker tag shopnow-backend:ci-${BUILD_NUMBER} \
                            "$DOCKERHUB_USERNAME/shopnow-backend:ci-${BUILD_NUMBER}"

                        docker tag shopnow-frontend:ci-${BUILD_NUMBER} \
                            "$DOCKERHUB_USERNAME/shopnow-frontend:ci-${BUILD_NUMBER}"

                        docker tag shopnow-admin:ci-${BUILD_NUMBER} \
                            "$DOCKERHUB_USERNAME/shopnow-admin:ci-${BUILD_NUMBER}"

                        docker push "$DOCKERHUB_USERNAME/shopnow-backend:ci-${BUILD_NUMBER}"
                        docker push "$DOCKERHUB_USERNAME/shopnow-frontend:ci-${BUILD_NUMBER}"
                        docker push "$DOCKERHUB_USERNAME/shopnow-admin:ci-${BUILD_NUMBER}"

                        

                        echo "All ShopNow images published successfully"
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'trivy-reports/*.json',
                             fingerprint: true
        }
    }
}
