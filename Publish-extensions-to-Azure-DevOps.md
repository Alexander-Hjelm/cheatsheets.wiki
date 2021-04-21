# Create a new publisher

https://marketplace.visualstudio.com/manage/publishers/

# Prequisites:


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

`npm run start:dev`

Injects into the iframe of the widget. Run this command, then check out the widget on your AzDo instance.

# Publish to marketplace (no local run needed)

local (dev):


npm run start:dev

publish:
npm install webpack@4.41.3 webpack-cli@3.3.10 webpack-dev-server@3.9.0
Generera en PAT med access till All Organizations
npm run publish

# Closing remarks

Full guide: https://docs.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops