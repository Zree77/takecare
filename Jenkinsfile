pipeline {
    agent any
    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '658469473117'
        ECR_REPO = 'takecare'
        EKS_CLUSTER = 'complaintbox-eks'
        IMAGE_URI = '658469473117.dkr.ecr.ap-south-1.amazonaws.com/takecare'
        NAMESPACE = 'takecare'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Semgrep SAST') {
            steps {
                 sh '''
                docker run --rm \
                 -v "$WORKSPACE:/src" \
                 semgrep/semgrep \
                 semgrep scan --config auto --json \
                 --output /src/semgrep-report.json /src || true
             '''
            }
        }
        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/src" \
                      aquasec/trivy:latest \
                      fs --format json \
                      --output /src/trivy-fs-report.json /src || true
                '''
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE_URI:build-$BUILD_NUMBER .
                    docker tag $IMAGE_URI:build-$BUILD_NUMBER $IMAGE_URI:latest
                '''
            }
        }
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v "$WORKSPACE:/src" \
                      -v /root/.cache:/root/.cache \
                      aquasec/trivy:latest \
                      image --format json \
                      --output /src/trivy-image-report.json \
                      $IMAGE_URI:build-$BUILD_NUMBER || true
                '''
            }
        }
        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr describe-repositories --repository-names $ECR_REPO --region $AWS_REGION >/dev/null 2>&1 || \
                    aws ecr create-repository --repository-name $ECR_REPO --region $AWS_REGION
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
                    docker push $IMAGE_URI:build-$BUILD_NUMBER
                    docker push $IMAGE_URI:latest
                '''
            }
        }
        stage('Configure EKS and Argo CD') {
            steps {
                sh '''
                    aws eks update-kubeconfig --region $AWS_REGION --name $EKS_CLUSTER
                    kubectl apply -f argocd/application.yaml
                '''
            }
        }
        stage('GitOps Image Update') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-credentials', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
                    sh '''
                        python3 -c "p='k8s/deployment.yaml'; s=open(p).read(); s=s.replace('$IMAGE_URI:latest', '$IMAGE_URI:build-$BUILD_NUMBER'); open(p,'w').write(s)"
                        git config user.name "Jenkins"
                        git config user.email "jenkins@localhost"
                        git add k8s/deployment.yaml
                        git commit -m "Deploy TakeCare build-$BUILD_NUMBER" || true
                        cat > /tmp/git-askpass.sh <<'EOF'
#!/bin/sh
case "$1" in
  *Username*) echo "$GIT_USER" ;;
  *Password*) echo "$GIT_TOKEN" ;;
esac
EOF
                        chmod +x /tmp/git-askpass.sh
                        export GIT_ASKPASS=/tmp/git-askpass.sh
                        export GIT_TERMINAL_PROMPT=0
                        git pull --rebase origin main
                        git push origin HEAD:main
                        rm -f /tmp/git-askpass.sh
                    '''
                }
            }
        }
        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/takecare -n $NAMESPACE --timeout=300s
                    kubectl get pods -n $NAMESPACE
                    kubectl get svc -n $NAMESPACE
                '''
            }
        }
        stage('ZAP DAST Scan') {
            steps {
                sh '''
                    mkdir -p zap-reports
                    kubectl port-forward -n $NAMESPACE svc/takecare-service 8000:80 --address 127.0.0.1 >/tmp/takecare-port-forward.log 2>&1 &
                    PF_PID=$!
                    sleep 10
                    docker run --rm --user root --network host \
                      -v "$WORKSPACE/zap-reports:/zap/wrk/:rw" \
                      ghcr.io/zaproxy/zaproxy:stable \
                      zap-baseline.py -t http://127.0.0.1:8000/ \
                      -J zap-report.json -r zap-report.html -I || true
                    kill $PF_PID 2>/dev/null || true
                '''
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'semgrep-report.json,trivy-fs-report.json,trivy-image-report.json,zap-reports/*', allowEmptyArchive: true
            sh 'docker image prune -f || true'
        }
        success {
            echo 'TakeCare DevSecOps pipeline completed successfully.'
        }
        failure {
            echo 'TakeCare pipeline failed. Check the failed stage.'
        }
    }
}
