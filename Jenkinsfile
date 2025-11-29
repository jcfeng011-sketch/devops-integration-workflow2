pipeline {
    agent any
    
    // environment { 
    //     DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
    //     VM1_CREDENTIALS = credentials('vm1-userpass')
    // }
    
    stages {
        stage('Initialize') {
            steps {
                script {
                    def dockerHome = tool 'docker-tool'
                    env.PATH = "${dockerHome}/bin:${env.PATH}"
                }
            }
        }

        stage('Checkout Code') {
            steps {
                git url: 'https://github.com/yelucpp/devops-integration-workflow.git',
                branch: 'leon',
                credentialsId: 'github-token'
            }
        }

        stage('Add build number') {
            steps {
                script {
                    sh ('sed -i "s/INSERT_BUILD_NUMBER/${BUILD_NUMBER}/g" index.html')
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_PASSWORD')]) {
                    script {
                        echo "The commit ID is: ${GIT_COMMIT}"

                        def image = docker.build(
                            "yelucpp/devops_workflow_integration_repo:${GIT_COMMIT}-${BUILD_NUMBER}",
                            "."
                        )

                        sh ('docker login --username \$DOCKERHUB_USERNAME --password \$DOCKERHUB_PASSWORD')
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }
        
        stage('Run Ansible') {
            steps {
                withCredentials([
                    usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_PASSWORD'),
                    usernamePassword(credentialsId: 'vm1-userpass', usernameVariable: 'VM_USER', passwordVariable: 'VM_PASS')
                ]) {
                    script {
                        def remote = [:]
                        remote.name = 'vm1'
                        remote.host = '10.0.0.3'
                        remote.user = VM_USER
                        remote.password = VM_PASS
                        remote.allowAnyHosts = true
                        
                        sshPut remote: remote, from: 'deploy_nginx.yml', into: '/home/leon/ansible/deploy_nginx.yml'
                        sshCommand remote: remote, 
                            command: """
                                ansible-playbook ansible/deploy_nginx.yml \
                                    -e DOCKERHUB_USERNAME=${DOCKERHUB_USERNAME} \
                                    -e DOCKERHUB_PASSWORD=${DOCKERHUB_PASSWORD}
                            """
                            // ,sudo: true
                    }
                }
            }
        }
    }
    // post {
    //     success {
    //         sh """
    //         curl -X POST https://webexapis.com/v1/messages \
    //         -H "Authorization: Bearer ${env.WEBEX_TOKEN}" \
    //         -H "Content-Type: application/json" \
    //         -d '{"roomId":"${env.WEBEX_ROOM_ID}","text":"Pipeline ran successfully. Build number is #${BUILD_NUMBER}!"}'
    //         """
    //     }
    //     failure {
    //         sh """
    //         curl -X POST https://webexapis.com/v1/messages \
    //         -H "Authorization: Bearer ${env.WEBEX_TOKEN}" \
    //         -H "Content-Type: application/json" \
    //         -d '{"roomId":"${env.WEBEX_ROOM_ID}","text":"Pipeline failed for build number #${BUILD_NUMBER}!"}'
    //         """
    //     }
    // }
}