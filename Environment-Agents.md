# Installation problems

## VS30063: You are not authorized to access https://dev.azure.com.

Use a custom PAT with full access

# Sample yaml

Run on local machine

```yaml
jobs:
  - deployment:
    variables:
      - group: 'PU Web - ${{parameters.variablegroup}}'
    environment:
      name: puplus-frontend-${{parameters.environment}}
      resourceType: virtualMachine

    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: web

          - task: ... 
```

## Troubleshoot service

Check services.msc