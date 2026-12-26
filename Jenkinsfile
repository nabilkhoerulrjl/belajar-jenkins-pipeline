pipeline {
    agent any

    environment {
        // Mengambil nilai rahasia dari Jenkins Credentials berdasarkan ID-nya
        MY_API_TOKEN = credentials('lab-api-token')
    }

    stages {
        stage('Test Credentials Aman') {
            steps {
                echo 'Mencoba akses credential di Bash dengan cara yang AMAN (kutip satu)...'
                sh '''
                    echo "Isi token (harus disensor Jenkins): $MY_API_TOKEN"
                    echo "Panjang karakter token: ${#MY_API_TOKEN}"
                '''
            }
        }
    }
}
