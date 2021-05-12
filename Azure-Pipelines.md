# Useful variables

- **System.Debug**: Verbose logging.
- **System.DefaultWorkingDirectory**: The local path on the agent where your source code files are downloaded. For example: c:\agent_work\1\s

# yaml pipelines

## Debug
Can only be done by setting the system.debud variable in yaml:
```yaml
variables:
- name: System.Debug
  value: true
```