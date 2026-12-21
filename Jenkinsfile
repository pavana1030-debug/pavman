pipeline { agent any

tools {
    maven 'Maven12'
    jdk 'JDK25'
}

stages {

    stage('Checkout') {
        steps {
            git branch: 'main',
                url: 'https://github.com/Naveen04jan/ven.git',
                credentialsId: 'github-token'
        }
    }

    stage('Build') {
        steps {
            bat 'mvn clean compile'
        }
    }

    stage('Test') {
        steps {
            bat 'mvn test'
        }
    }

    stage('Package') {
        steps {
            bat 'mvn package'
        }
    }

    stage('Run Application') {
        steps {
            bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
        }
    }
}



}



