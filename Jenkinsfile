pipeline {
    agent any
    environment {
        // ID 'MY_API_TOKEN' を環境変数 'API_KEY' に割り当て
        API_KEY = credentials('TEST_PASSWORD')
    }
    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
		echo "${API_KEY}"
            }
        }
    }
}