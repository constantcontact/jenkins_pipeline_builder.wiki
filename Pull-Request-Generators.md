### Pull Request Generator

The pull request generator will generate pipelines for pull requests that are noticed on your repo. It will also remove old pipelines from Jenkins if the pull_request is closed.  Note that jobs declared in the pull_request_generator job must also be added to the project.yaml, just like any other job.

If you need to modify job parameters please just specify that in the jobs section like the example below.

When running a project through this module, the project {{name}} is appended with "-PR##" where ## is the number of the pull request.

You can also use {{pull_request_number}} to get just the number of the PR inside of the Pull Request Job's YAML (Not the generator job!)

```yaml
- job:
    name: '{{name}}-ReqGen'
    job_type: pull_request_generator
    git_url: 'https://www.github.com/'
    git_repo: 'jenkins_pipeline_builder'
    git_org: 'constantcontact'
    jobs:
      - '{{name}}-Job1': # declare in project.yaml also
          publishers:
            - downstream:
                project: '{{name}}-Job2'
      - '{{name}}-Job2': # declare in project.yaml also
          discard_old:
            number: '100'
      - '{{name}}-Job3'
    builders:
        - shell_command: |
            generate -v || gem install jenkins_pipeline_builder
            generate pipeline pull_request pipeline/ {{name}}
```

PR Jobs can also be generated manually:
```bash
generate pipeline -c config/login.yaml pull_request pipeline/
```