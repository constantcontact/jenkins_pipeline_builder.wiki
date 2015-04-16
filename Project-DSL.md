Projects are the skeleton of your pipeline. Each project sets some values and then declares which jobs are included. It is common to store all of your projects in a single file, but you can store them in as many files as you want. Because you can/override variables in projects you can have a different project for different environments. Each project would provide the environment variable and anything else that's custom to that environment, but likely include the same jobs.

The name variable in a project works like any other variable, but it is also used to specify a single project when running the generator.

### Project DSL
```yaml
- project:
    name: Your project name
    jobs:
      - Job1
      - Job2
          param1: value1 # pass value1 as param to Job2
```