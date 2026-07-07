pipeline {
    // Runs on the Docker-based Linux agent (has terraform + ansible)
    agent { label 'linux' }

    parameters {
        choice(name: 'ACTION', choices: ['apply', 'destroy'],
               description: 'apply = build the site, destroy = tear everything down')
    }

    environment {
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
        TF_IN_AUTOMATION      = 'true'
    }

    stages {

        stage('Checkout from GitHub') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                dir('terraform') {
                    sh 'terraform init -input=false'
                }
            }
        }

        stage('Terraform Plan') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                dir('terraform') {
                    sh 'terraform plan -input=false -out=tfplan'
                }
            }
        }

        stage('Terraform Apply') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                dir('terraform') {
                    sh 'terraform apply -input=false -auto-approve tfplan'
                }
            }
        }

        stage('Ansible - Deploy Website') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                dir('ansible') {
                    // Give the instance a moment to finish booting
                    sh 'sleep 30'
                    sh 'ansible-playbook -i inventory.ini site.yml'
                }
            }
        }

        stage('Validation - Site is up') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                dir('terraform') {
                    script {
                        def siteUrl = sh(script: 'terraform output -raw website_url',
                                         returnStdout: true).trim()
                        echo "Validating ${siteUrl} ..."
                        sh """
                            for i in \$(seq 1 10); do
                                CODE=\$(curl -s -o /dev/null -w '%{http_code}' ${siteUrl}) || CODE=000
                                echo "Attempt \$i -> HTTP \$CODE"
                                if [ "\$CODE" = "200" ]; then
                                    echo "SUCCESS: Website is accessible at ${siteUrl}"
                                    exit 0
                                fi
                                sleep 10
                            done
                            echo "FAILURE: Website did not return HTTP 200"
                            exit 1
                        """
                    }
                }
            }
        }

        stage('Terraform Destroy') {
            when { expression { params.ACTION == 'destroy' } }
            steps {
                dir('terraform') {
                    sh 'terraform destroy -input=false -auto-approve'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished successfully!'
        }
        failure {
            echo 'Pipeline failed - check the stage logs above.'
        }
    }
}
