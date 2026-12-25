pipeline {
    agent any

    stages {
        stage('Basic Steps: Timeout & Retry') {
            steps {
                timeout(time: 1, unit: 'MINUTES') {
                    retry(2) {
                        echo 'Menjalankan step dengan pengaman timeout & retry...'
                        sleep time: 2, unit: 'SECONDS'
                    }
                }
            }
        }

        stage('Dir & Utility Steps') {
            steps {
                // Pindah ke folder 'build-output' (otomatis dibuat kalau belum ada)
                dir('build-output') {
                    writeFile file: 'info.txt', text: 'Build sukses dari Jenkins Pipeline!'
                    sh '''
                        echo "Lokasi folder saat ini:"
                        pwd
                        echo "Isi folder:"
                        ls -la
                    '''
                }
                // Di luar blok dir, lokasi otomatis balik ke root workspace
                sh 'pwd'
            }
        }

        stage('Script Step & Capture Output') {
            steps {
                script {
                    // Tangkap output perintah git ke variabel Groovy
                    def commitHash = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    echo "Short Commit Hash: ${commitHash}"

                    // Cek apakah file yang kita bikin di stage sebelumnya ada
                    if (fileExists('build-output/info.txt')) {
                        def isiFile = readFile('build-output/info.txt')
                        echo "File ditemukan! Isinya: ${isiFile}"
                    } else {
                        error 'File build-output/info.txt tidak ditemukan!'
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Membersihkan folder build-output...'
            sh 'rm -rf build-output'
        }
    }
}
