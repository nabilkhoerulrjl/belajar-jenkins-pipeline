pipeline {
    agent none

    stages {
        stage('1. Parallel + Sequential Stages') {
            failFast true
            parallel {
                stage('Jalur Frontend') {
                    stages {
                        stage('Build FE') {
                            agent any
                            steps {
                                echo '[FE] Building Frontend...'
                                sleep 2
                            }
                        }
                        stage('Test FE') {
                            agent any
                            steps {
                                echo '[FE] Testing Frontend...'
                                sleep 2
                            }
                        }
                    }
                }

                stage('Jalur Backend') {
                    stages {
                        stage('Build BE') {
                            agent any
                            steps {
                                echo '[BE] Building Backend...'
                                sleep 3
                            }
                        }
                        stage('Test BE') {
                            agent any
                            steps {
                                echo '[BE] Testing Backend...'
                                sleep 2
                            }
                        }
                    }
                }
            }
        }

        stage('2. Matrix Testing') {
            matrix {
                axes {
                    axis {
                        name 'NODE_VERSION'
                        values '18', '20'
                    }
                    axis {
                        name 'TARGET_OS'
                        values 'ubuntu', 'alpine'
                    }
                }
                excludes {
                    exclude {
                        axis {
                            name 'NODE_VERSION'
                            values '18'
                        }
                        axis {
                            name 'TARGET_OS'
                            values 'alpine'
                        }
                    }
                }
                stages {
                    stage('Test Combination') {
                        agent any
                        steps {
                            echo "Menjalankan test di Node ${NODE_VERSION} - OS ${TARGET_OS}"
                            sleep 2
                        }
                    }
                }
            }
        }
    }
}
