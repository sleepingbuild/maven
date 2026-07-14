pipeline {
    agent any

    stages {
        stage('1. Kéo Code (Checkout)') {
            steps {
                // Jenkins sẽ tự động clone code từ Github về thư mục làm việc của nó
                checkout scm
            }
        }

        stage('2. Biên dịch (Build)') {
            steps {
                echo 'Kiểm tra đường dẫn Maven đang dùng:'
                sh 'which mvn'
                sh 'ls -l $(which mvn)'
                echo 'Đang tiến hành biên dịch dự án Maven...'
                sh 'mvn -B -DskipTests clean package'
            }
        }

        stage('3. Chạy Kiểm Thử (Test)') {
            steps {
                echo 'Đang tiến hành chạy các bài Unit Test...'
                sh 'mvn test'
            }
            post {
                always {
                    // Thu thập báo cáo JUnit Test để hiển thị trực quan lên Jenkins
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
    }
}

