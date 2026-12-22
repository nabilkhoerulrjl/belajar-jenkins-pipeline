pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo '1. Menjalankan proses Build...'
            }
            post {
                success {
                    echo '[POST-STAGE] Stage Build sukses!'
                }
                always {
                    echo '[POST-STAGE] Stage Build selesai (always).'
                }
            }
        }

        stage('Test') {
            steps {
                echo '2. Menjalankan proses Test...'
                // Nanti di percobaan ke-2, hapus tanda // di baris bawah ini:
                // sh 'exit 1'
            }
            post {
                failure {
                    echo '[POST-STAGE] Waduh, Stage Test GAGAL!'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo '3. Menjalankan proses Deploy...'
            }
        }
    }

    post {
        always {
            echo '[POST-PIPELINE] Pipeline selesai dijalankan.'
        }
        success {
            echo '[POST-PIPELINE] SEMUA SUKSES! Kirim notif hijau.'
        }
        failure {
            echo '[POST-PIPELINE] PIPELINE GAGAL! Kirim alert merah.'
        }
        changed {
            echo '[POST-PIPELINE] STATUS BERUBAH dari build sebelumnya!'
        }
    }
}
