## Create a new publisher

https://marketplace.visualstudio.com/manage/publishers/

## Build locally

`npm run package:dev`

## Publish build

https://marketplace.visualstudio.com/manage/publishers/

Click **New Extension** -> Azure DevOps

Upload the .visx-file from ./out/.

Make sure to share the extension with your organization, from the Manage Publishers page.

## Install extension

From the AzDo ogranization, got to organisation settings -> Extensions and install from there.

## Run and test locally

`npm run start:dev`

Injects into the iframe of the widget. Run this command, then check out the widget on your AzDo instance.

## Closing remarks

Full guide: https://docs.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops