pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP = 'shopcalc-208'
        PORT = '8208'
        REG_NO = 'FA23-BSE-208'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Docker Image') {
            steps {
                sh 'docker build -t $APP:$BUILD_NUMBER .'
            }
        }
        stage('Approve') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy build ${env.BUILD_NUMBER}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP || true
                    docker run -d --name $APP --restart unless-stopped -e REG_NO=$REG_NO -p $PORT:8080 $APP:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    for i in $(seq 1 15); do
                        curl -fs http://localhost:$PORT/health && break
                        sleep 2
                    done
                    r1=$(curl -fs "http://localhost:$PORT/score?x=5")
                    r2=$(curl -fs "http://localhost:$PORT/score?x=10")
                    echo "score(5)=$r1 score(10)=$r2"
                    test "$r1" = "15"
                    test "$r2" = "30"
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: build ${env.BUILD_NUMBER} of shopcalc-208 is deployed"
        }
        failure {
            echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the red stage"
        }
        always {
            sh 'docker image prune -af'
        }
    }
}
