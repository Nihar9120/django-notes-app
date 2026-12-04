
pipeline{
    agent{
        label 'preeti'
    }
    stages{
        stage("Clone"){
            steps{
                scripts{
                    echo "This is cloning the code"
                    code_checkout("https://github.com/Nihar9120/django-notes-app.git", "dev")
                    echo "Code Cloning successfully"
                }
            }
        }
        stage("Build"){
            steps{
                scripts{
                    echo "Building the docker image"
                    docker_build("django-notes-app","latest","nihar9120")
                    echo "successfully created image"
                }
            }
        }
        stage("Push docker img"){
            steps{
                scripts{
                    docker_push("nihar9120","django-notes-app","latest")
                }
              }
            }
        }
        stage("Deployment"){
            steps{
                scripts{
                    docker_compose()
                }
            }
        }
    }
}
