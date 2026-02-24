pipeline {
    agent any

    environment {
        DEPLOY_DIR = "/home/fronture/nextApp/pipescript"
        APP_NAME = "next"
    }

    stages {

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Project') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Create Artifact') {
            steps {
                sh '''
                    tar -czf next_app.tar.gz *
                    chmod 777 next_app.tar.gz
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    cp next_app.tar.gz $DEPLOY_DIR
                    cd $DEPLOY_DIR
                    tar -xzf next_app.tar.gz
                    npm install --production
                '''
            }
        }

        stage('PM2 Restart or Start') {
            steps {
                sh '''
                    if pm2 list | grep -q "$APP_NAME"; then
                        echo "PM2 process exists. Restarting..."
                        pm2 restart $APP_NAME
                    else
                        echo "PM2 process not found. Starting..."
                        pm2 start npm --name "$APP_NAME" -- start
                    fi

                    pm2 save
                '''
            }
        }
    }
}