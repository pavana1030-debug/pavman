pipeline { agent any

tools {
    maven 'Maven'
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


webhook url: https://webhook.site/50c0eaef-a3fb-45df-9ad1-efd2c26e3c5b
