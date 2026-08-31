pipeline {
    agent any

    environment {
        APP_NAME='testapp'
        URL_DOCKERHUB='url'
        USER_NAME='folldi'
        GIT_URL='https://github.com/folldi/git_remote.git/'
    }
    
    stages {
        stage('Stage 1') {
            steps {
                echo 'Hello world!'
                git clone 'https://github.com/folldi/git_remote.git/'
            }
        }
        stage('Test') {
            steps{
                echo 'Stage = Test!'
            }
            post {
                always {
                    echo 'Test = OK!'
                }
            }
        }
    }
}
