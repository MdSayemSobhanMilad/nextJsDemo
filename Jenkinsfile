pipeline {
    agent any

    environment {
        NODE_HOME = "/home/fronture/.nvm/versions/node/v20.20.0"
        PATH = "${NODE_HOME}/bin:${env.PATH}"
        APP_DIR = "/home/fronture/nextApp/pipescript"
        APP_NAME = "next"
    }

    stages {

        stage('Check Node') {
            steps {
                sh '''
                    echo "Node Version:"
                    node -v
                    echo "NPM Version:"
                    npm -v
                '''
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

        stage('Deploy with PM2') {
            steps {
                sh '''
                    cd $WORKSPACE

                    echo "Copying build to deployment directory..."
                    rm -rf $APP_DIR/*
                    cp -r . $APP_DIR/

                    cd $APP_DIR

                    echo "Installing production dependencies..."
                    npm install --production

                    echo "Checking PM2 process..."

                    if pm2 list | grep -q $APP_NAME; then
                        echo "App exists. Restarting..."
                        pm2 restart $APP_NAME
                    else
                        echo "App not running. Starting..."
                        pm2 start npm --name "$APP_NAME" -- start
                    fi

                    pm2 save
                '''
            }
        }
    }

    post {
        success {
            echo " Deployment Successful!"
        }
        failure {
            echo " Deployment Failed!"
        }
    }
}