pipeline{
    // agent { label 'dev' };
    agent any;
    stages{
        stage("code"){
            steps{
              git url: "https://github.com/ShubhamK0816/two-tier-flask-app.git", branch: "master"
            }
        }
        stage("Trivy File System Scan"){
            steps{
                // sh "trivy fs --cache-dir /tmp/trivy-cache -o results.json ."
                sh "trivy fs --cache-dir /tmp/trivy-cache ."
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t two-tier-flask-app ."
            }            
        }
        stage("Test"){
            steps{
                echo "testing"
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
    always {
        script {
            def status = currentBuild.currentResult
            def statusColor = (status == 'SUCCESS') ? '#28a745' : (status == 'UNSTABLE' ? '#ffc107' : '#dc3545')

            emailext(
                from: 'Jenkins CI <shubhamkulkarni857@gmail.com>',
                to: 'shubhamkulkarni857@gmail.com',
                attachLog: true,
                subject: "Build ${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <div style="font-family: Arial, sans-serif; border: 1px solid #ddd; border-radius: 6px; padding: 16px; max-width: 500px;">
                        <h3 style="margin-top: 0;">Jenkins Build Report</h3>
                        <p><strong>Job:</strong> ${env.JOB_NAME}</p>
                        <p><strong>Build Number:</strong> #${env.BUILD_NUMBER}</p>
                        <p>
                            <strong>Status:</strong> 
                            <span style="background-color: ${statusColor}; color: #ffffff; padding: 3px 8px; border-radius: 4px; font-weight: bold;">
                                ${status}
                            </span>
                        </p>
                        <p style="margin-bottom: 0;">
                            <a href="${env.BUILD_URL}console" style="color: #0366d6; text-decoration: none; font-weight: bold;">
                                View Console Output &rarr;
                            </a>
                        </p>
                    </div>
                """
            )
        }
    }
}
}