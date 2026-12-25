pipeline {
    agent none

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 5, unit: 'MINUTES')
    }

    parameters {
        choice(
            name: 'TARGET_ENV',
            choices: ['staging', 'production'],
            description: 'Pilih environment tujuan deploy'
        )
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Centang untuk menjalankan Unit Test'
        )
    }

    stages {
        stage('Build') {
            agent any
            steps {
                echo "Membangun aplikasi untuk environment: ${params.TARGET_ENV}"
            }
        }

        stage('Unit Test') {
            agent any
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                echo 'Menjalankan Unit Test...'
            }
        }

        stage('Approval Production') {
            when {
                beforeInput true   // <-- WAJIB! Cek 'when' dulu sebelum nampilin tombol input
                expression { params.TARGET_ENV == 'production' }
            }
            input {
                message 'Yakin mau deploy ke server PRODUCTION?'
                ok 'Gas Deploy!'
            }
            steps {
                echo 'Approval diterima oleh manusia!'
            }
        }

        stage('Deploy') {
            agent any
            steps {
                echo "Berhasil deploy aplikasi ke server ${params.TARGET_ENV}!"
            }
        }
    }
}
