pipeline {
    agent none

    // Environment level GLOBAL (bisa dipakai semua stage & post)
    environment {
        APP_NAME   = 'belajar-nodejs-app'
        DEPLOY_ENV = 'development'
    }

    stages {
        stage('Build Info & Global Vars') {
            agent any
            steps {
                echo "=== INFO DARI GROOVY ==="
                echo "Job Name     : ${env.JOB_NAME}"
                echo "Build Number : ${env.BUILD_NUMBER}"
                echo "Node Name    : ${env.NODE_NAME}"
                echo "App Name     : ${APP_NAME}"
                echo "Deploy Env   : ${DEPLOY_ENV}"

                // Akses langsung dari Bash pakai kutip satu ('...')
                sh '''
                    echo "=== INFO DARI BASH (OS ENV) ==="
                    echo "APP_NAME di Linux    : $APP_NAME"
                    echo "DEPLOY_ENV di Linux  : $DEPLOY_ENV"
                    echo "BUILD_NUMBER di Linux: $BUILD_NUMBER"
                '''
            }
        }

        stage('Override Env & Update Description') {
            agent any
            // Environment level LOKAL (hanya berlaku di stage ini)
            environment {
                DEPLOY_ENV = 'production'  // Menimpa nilai 'development' di atas
                STAGE_TAG  = "v1.0.${env.BUILD_NUMBER}"
            }
            steps {
                echo "Deploy Env di stage ini (di-override): ${DEPLOY_ENV}"
                echo "Tag versi rilis: ${STAGE_TAG}"

                script {
                    // Ubah deskripsi build biar muncul langsung di sidebar Build History
                    currentBuild.description = "Release ${STAGE_TAG} ke ${DEPLOY_ENV}"
                }
            }
        }

        stage('Cek Env Setelah Override') {
            agent any
            steps {
                // Harusnya balik lagi ke 'development', dan STAGE_TAG sudah tidak ada (null)
                echo "Deploy Env balik lagi ke global: ${DEPLOY_ENV}"
                echo "Cek STAGE_TAG di luar stage-nya: ${env.STAGE_TAG}"
            }
        }
    }

    post {
        always {
            echo "Build #${env.BUILD_NUMBER} untuk ${APP_NAME} selesai dalam ${currentBuild.durationString}"
        }
    }
}pipeline {
    agent none

    // Environment level GLOBAL (bisa dipakai semua stage & post)
    environment {
        APP_NAME   = 'belajar-nodejs-app'
        DEPLOY_ENV = 'development'
    }

    stages {
        stage('Build Info & Global Vars') {
            agent any
            steps {
                echo "=== INFO DARI GROOVY ==="
                echo "Job Name     : ${env.JOB_NAME}"
                echo "Build Number : ${env.BUILD_NUMBER}"
                echo "Node Name    : ${env.NODE_NAME}"
                echo "App Name     : ${APP_NAME}"
                echo "Deploy Env   : ${DEPLOY_ENV}"

                // Akses langsung dari Bash pakai kutip satu ('...')
                sh '''
                    echo "=== INFO DARI BASH (OS ENV) ==="
                    echo "APP_NAME di Linux    : $APP_NAME"
                    echo "DEPLOY_ENV di Linux  : $DEPLOY_ENV"
                    echo "BUILD_NUMBER di Linux: $BUILD_NUMBER"
                '''
            }
        }

        stage('Override Env & Update Description') {
            agent any
            // Environment level LOKAL (hanya berlaku di stage ini)
            environment {
                DEPLOY_ENV = 'production'  // Menimpa nilai 'development' di atas
                STAGE_TAG  = "v1.0.${env.BUILD_NUMBER}"
            }
            steps {
                echo "Deploy Env di stage ini (di-override): ${DEPLOY_ENV}"
                echo "Tag versi rilis: ${STAGE_TAG}"

                script {
                    // Ubah deskripsi build biar muncul langsung di sidebar Build History
                    currentBuild.description = "Release ${STAGE_TAG} ke ${DEPLOY_ENV}"
                }
            }
        }

        stage('Cek Env Setelah Override') {
            agent any
            steps {
                // Harusnya balik lagi ke 'development', dan STAGE_TAG sudah tidak ada (null)
                echo "Deploy Env balik lagi ke global: ${DEPLOY_ENV}"
                echo "Cek STAGE_TAG di luar stage-nya: ${env.STAGE_TAG}"
            }
        }
    }

    post {
        always {
            echo "Build #${env.BUILD_NUMBER} untuk ${APP_NAME} selesai dalam ${currentBuild.durationString}"
        }
    }
}
