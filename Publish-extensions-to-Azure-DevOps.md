# Create a new publisher

https://marketplace.visualstudio.com/manage/publishers/

# Prequisites:
`npm install webpack@4.41.3 webpack-cli@4.5.0 webpack-dev-server@3.9.0`
`killall -9 webpack`

# Build locally

`npm run package:dev`

## Publish local build

https://marketplace.visualstudio.com/manage/publishers/

Click **New Extension** -> Azure DevOps

Upload the .visx-file from ./out/.

Make sure to share the extension with your organization, from the Manage Publishers page.

## Install extension

From the AzDo ogranization, got to organisation settings -> Extensions and install from there.

## Run and test locally

`webpack serve --mode development`

Injects into the iframe of the widget. Run this command, then check out the widget on your AzDo instance.

**Note** Make sure you nagivate to https://localhost:3000/ and proceed past the security warning.

# Publish to marketplace (no local run needed)

Generate a PAT with access to All Organizations
`npm run publish`
or
`npm run publish-extension`

# Change scopes

- Add new scopes in
- build and package a new version
- publish the new version in "Manage Extensions"
- In the Extensions page of Organization Settings, make sure to authorize the extension with the new scopes

# Troubleshooting

## Widget failed to load

Most likely navigate to https://localhost:3000/ and click past the security warning

## Tasks

### Task says an npm package cannot be found

Run npm install both in the prkoject folder and inside the task folder

### Duplicate identifier 'IteratorResult'.

Upgrade @types/node to latest version

# Closing remarks

Full guide: https://docs.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops