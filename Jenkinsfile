pipeline {
  agent any

  stages {

    stage('Get Build Files') {
      steps {
        echo 'Getting Git Repo'
        git(url: 'git@github.com:bglogowski/cloud-lab.git',
            credentialsId: 'jenkins',
            branch: 'main'
        )
      }
    }

  }

}
