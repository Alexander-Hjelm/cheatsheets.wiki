## Sample task, Manage on machine

Ensure that webite is set up

```yaml

- task: IISWebAppManagementOnMachineGroup@0
displayName: 'Create App Pool and Website'
inputs:
WebsiteName: $(WebsiteName)
WebsitePhysicalPath: $(WebsitePhysicalPath)
CreateOrUpdateAppPoolForWebsite: true
AppPoolNameForWebsite: $(WebsiteName)
AddBinding: true
Bindings: '{​​​​​"bindings":[
                {​​​​​
"protocol":"http",
"ipAddress":"*",
"port":"80",
"hostname":"$(Hostname)",
"sslThumbprint":"",
"sniFlag":false
                }​​​​​,
                {​​​​​
"protocol":"http",
"ipAddress":"$(IpAddress)",
"port":"80",
"hostname":"",
"sslThumbprint":"",
"sniFlag":false
                }​​​​​,
                {​​​​​
"protocol":"https",
"ipAddress":"*",
"port":"443",
"hostname":"$(Hostname)",
"sslThumbprint":"$(SSLThumbprint)",
"sniFlag":true
                }​​​​​
]}​​​​​'
IPAddress: $(IpAddress)
AppPoolName: $(WebsiteName)
WindowsAuthenticationForWebsite: true
AppPoolIdentityForWebsite: 'specificUser'
AppPoolUsernameForWebsite: ALECTA\$(AppPoolUserName)
AppPoolPasswordForWebsite: $(AppPoolPassword)
```

## Sample task, Deploy

```yaml
- task: IISWebAppDeploymentOnMachineGroup@0
displayName: 'Deploy IIS Website'
inputs:
WebSiteName: $(WebsiteName)
Package: '$(Pipeline.Workspace)/Alecta-Fastigheter.Web/Archive/**/PackageTmp'
RemoveAdditionalFilesFlag: true
XmlVariableSubstitution: false
takeAppOfflineFlag: false
```

## Find website name, path and status

Use *Internet Information Services (IIS) Manager* from windows-menu. Look under Sites.