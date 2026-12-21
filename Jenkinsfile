pipeline {
    agent any
    triggers { pollSCM('* * * * *') }
    options { disableConcurrentBuilds() }
    environment {
        APP    = 'shopcalc-53'
        PORT   = '8053'
        REG_NO = 'FA23-BSE-053'
    }
    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Docker image') {
            steps { sh 'docker build -t $APP:$BUILD_NUMBER .' }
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
                    docker run -d --name $APP --restart unless-stopped \
                      -e REG_NO=$REG_NO -p $PORT:8080 $APP:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke test') {
            steps {
                sh '''
                    sleep 5
                    test "$(curl -fsS "http://localhost:$PORT/score?x=5")"  = "51"
                    test "$(curl -fsS "http://localhost:$PORT/score?x=10")" = "101"
                '''
            }
        }
    }
    post {
        success { echo "SUCCESS: build ${env.BUILD_NUMBER} is live on port ${env.PORT}" }
        failure { echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the red stage" }
        always  { sh 'docker image prune -af' }
    }
}
