pipeline {
    agent any

    tools {
        nodejs 'Node20'   // The name you set in Jenkins
    }

    environment {
        APP_DIR = "/home/fronture/nextApp/pipescript"
        APP_NAME = "next"
    }

    stages {
        stage('Check Node') {
            steps {
                sh 'node -v'
                sh 'npm -v'
            }
        }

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

        // stage('Deploy with PM2') {
        //     steps {
        //         sh '''
        //             cd $WORKSPACE
        //             rm -rf $APP_DIR/*
        //             cp -r . $APP_DIR/
        //             cd $APP_DIR

        //             npm install --production

        //             if pm2 list | grep -q $APP_NAME; then
        //                 pm2 restart $APP_NAME
        //             else
        //                 pm2 start npm --name "$APP_NAME" -- start
        //             fi

        //             pm2 save
        //         '''
        //     }
        // }

        // stage('Deploy with PM2') {
        //     steps {
        //         sh '''
        //         cd $WORKSPACE
        //         pm2 stop demonext || true
        //         pm2 delete demonext || true
        //         pm2 start npm --name demonext -- run start
        //         pm2 save
        //         '''
        //     }
        // }

        stage('Deploy with PM2') {
            steps {
                sh '''
                    cd $WORKSPACE

                    # Clear old app
                    rm -rf $APP_DIR/*
            
                    # Copy latest build
                    cp -r . $APP_DIR/
            
                    cd $APP_DIR

                    # Install only production dependencies
                    npm install --production

                    # Restart or start app
                    if pm2 list | grep -q "$APP_NAME"; then
                    pm2 restart $APP_NAME --update-env
                    else
                    pm2 start npm --name "$APP_NAME" -- run start --update-env
                    fi

                    # Save PM2 state
                    pm2 save
                '''
            }
        }
    }

    post {
        success { echo "Deployment Successful!" }
        failure { echo "Deployment Failed!" }
    }
}