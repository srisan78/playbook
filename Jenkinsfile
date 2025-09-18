pipeline {
    agent any

    stages {
        stage('git clone') {
            steps {
                git 'https://github.com/srisan78/playbook.git'
        }
        }
        stage('Run ansible playbook') {
            steps {
                ansiblePlaybook credentialsId: 'ansible-ssh', installation: 'ansible', inventory: 'inventory.ini', playbook: 'install_apache.yml', vaultTmpPath: ''
            }
        }
    }
}
