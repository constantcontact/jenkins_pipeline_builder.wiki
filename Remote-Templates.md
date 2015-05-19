A template allows code reuse, making it easier to update jobs that are shared between different pipelines.  A template can be required from the dependencies section of the project.yaml as seen below: 

```yaml
- dependencies:
  - source:
      url: 'https://github.com/foo/jenkins-pipeline-templates/archive/master.tar.gz'
      verify_ssl: true
      version: newest
      templates:
        - name: test-template

- project:
    name: template_example
    description: 'Generated from a script, edit with caution'
    git_url: git@github.com:foo/bar.git
    git_branch: master
    jobs:
      - 'Template-{{name}}-Commit' # declared in test-template
```

### Template Project Structure
The template git repo should have the following structure:
```
jenkins-pipeline-templates
|
|
+---test_template
|       |
|       +---1
|       |   |
|       |   +---config
|       |   |
|       |   +---pipeline
|       |
|       +---2
|       |   +---config
|       |   |
|       |   +---pipeline
|
+---another_test_template
|
(etc)
```
Notice that a single template repo can have multiple templates inside of it.  The largest version number is considered the newest version of the template.
