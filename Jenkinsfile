pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/srisan78/playbook.git'
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                withEnv(["ANSIBLE_HOST_KEY_CHECKING=False"]) {
                    ansiblePlaybook(
                        playbook: 'install_apache.yml',
                        inventory: 'inventory.ini',
                        credentialsId: 'ansible-ssh',
                        installation: 'ansible'
                    )
                }
            }
        }
    }
}
