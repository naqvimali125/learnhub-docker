pipeline {
    agent any

    triggers { githubPush() }

    options {
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        APP_REPO  = 'https://github.com/naqvimali125/learnhub-docker.git'
        TEST_REPO = 'https://github.com/naqvimali125/learnhub-selenium-tests.git'
        OWN_EMAIL = 'naqvimali125@gmail.com'
    }

    stages {
        stage('Checkout application') {
            steps {
                git branch: 'main', url: env.APP_REPO
                script {
                    env.COMMIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.COMMIT_EMAIL = sh(script: "git log -1 --pretty=format:'%ae'", returnStdout: true).trim()
                    echo "Last commit ${env.COMMIT_SHA} by ${env.COMMIT_EMAIL}"
                }
            }
        }

        stage('Fetch test code') {
            steps {
                dir('selenium-tests') {
                    git branch: 'main', url: env.TEST_REPO
                }
            }
        }

        stage('Syntax check in container') {
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            steps {
                sh '''python -c "import ast,glob; [ast.parse(open(f).read()) for f in glob.glob('**/*.py', recursive=True)]; print('Python syntax OK')"'''
            }
        }

        stage('Prepare environment') {
            steps {
                sh 'cp -n .env.docker.example .env || true'
            }
        }

        stage('Deploy application') {
            steps {
                sh 'docker compose -f docker-compose.jenkins.yml down || true'
                sh 'docker compose -f docker-compose.jenkins.yml up -d'
            }
        }

        stage('Wait for application') {
            steps {
                sh '''
                for i in $(seq 1 30); do
                  code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8081/health/ || true)
                  echo "Attempt $i: HTTP $code"
                  if [ "$code" = "200" ]; then exit 0; fi
                  sleep 6
                done
                docker logs --tail 40 learnhub_ci_web
                exit 1
                '''
            }
        }

        stage('Build Selenium test image') {
            steps {
                sh 'docker build -t learnhub-selenium:latest selenium-tests'
            }
        }

        stage('Run Selenium tests') {
            steps {
                script {
                    def rc = sh(returnStatus: true, script: '''
                        set +e
                        mkdir -p test-results
                        docker run --rm --network host \
                          -e BASE_URL=http://localhost:8081 \
                          -e PYTHONDONTWRITEBYTECODE=1 \
                          -v "$PWD/test-results:/results" \
                          learnhub-selenium:latest \
                          pytest -v -p no:cacheprovider --junitxml=/results/report.xml > test-results/console.txt 2>&1
                        status=$?
                        docker run --rm -v "$PWD/test-results:/results" --entrypoint chown learnhub-selenium:latest -R $(id -u):$(id -g) /results || true
                        grep -E "::.* (PASSED|FAILED|ERROR)" test-results/console.txt | sed -E 's/ +\\[ *[0-9]+%\\]//' > test-results/details.txt || true
                        tail -1 test-results/console.txt > test-results/summary.txt || true
                        exit $status
                    ''')
                    sh 'cat test-results/console.txt || true'
                    env.TEST_RC = rc.toString()
                    if (rc != 0) {
                        currentBuild.result = 'UNSTABLE'
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                try {
                    junit allowEmptyResults: true, testResults: 'test-results/report.xml'
                } catch (err) {
                    echo 'JUnit report not published'
                }

                def committer = env.COMMIT_EMAIL ?: ''
                def recipients = []
                if (committer != '' && !committer.endsWith('noreply.github.com')) {
                    recipients << committer
                }
                if (committer != env.OWN_EMAIL) {
                    recipients << env.OWN_EMAIL
                }

                def summaryLine = fileExists('test-results/summary.txt') ? readFile('test-results/summary.txt').replaceAll('=', '').trim() : 'The tests did not run'
                def details = fileExists('test-results/details.txt') ? readFile('test-results/details.txt').trim() : 'No test details available'

                emailext(
                    from: env.OWN_EMAIL,
                    to: recipients.join(','),
                    subject: "Selenium test results, build #${env.BUILD_NUMBER}: ${currentBuild.currentResult} (${summaryLine})",
                    body: "Build status: ${currentBuild.currentResult}\nTest summary: ${summaryLine}\nCommit: ${env.COMMIT_SHA ?: 'unknown'} by ${committer}\nJob: ${env.JOB_NAME} #${env.BUILD_NUMBER}\nBuild URL: ${env.BUILD_URL}\n\nTest results:\n${details}\n",
                    attachmentsPattern: 'test-results/report.xml,test-results/console.txt'
                )
            }
        }
    }
}
