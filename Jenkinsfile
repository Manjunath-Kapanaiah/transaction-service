stage('Trigger GitLab Auth Pipeline') {
    steps {
        sh '''
        curl --request POST \
          --form token=GITLAB_TRIGGER_TOKEN \
          --form ref=main \
          https://gitlab.com/api/v4/projects/PROJECT_ID/trigger/pipeline
        '''
    }
}
