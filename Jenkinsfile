pipeline{
    // agent { label 'dev' };
    agent any;
    stages{
        stage("code"){
            steps{
              git url: "https://github.com/ShubhamK0816/two-tier-flask-app.git", branch: "master"
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t two-tier-flask-app ."
            }            
        }
        stage("Test"){
            steps{
                echo "testing jenkins"
            }
        }
        stage("Push to Docker Hub"){
            steps{
                withCredentials([usernamePassword(credentialsId:"dockerHubCreds",
                passwordVariable: "dockerHubPass", 
                usernameVariable: "dockerHubUser"
                )]){
                    
                sh "docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}"
                sh "docker image tag two-tier-flask-app ${env.dockerHubUser}/two-tier-flask-app"
                sh "docker push ${env.dockerHubUser}/two-tier-flask-app"
                }
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose up -d --build flask-app"
            }
        }
    }
    post {
    success {
      emailtext(
        subject: "Build Successful",
        body: "Good News: Your build was successful!",
        to: 'shubhamkulkarni857@gmail.com'
      )
    }
    failure {
        emailtext(
        subject: "Build Failed",
        body: "Bad News: Your build was Failed!",
        to: 'shubhamkulkarni857@gmail.com'
      )
    }
}
}