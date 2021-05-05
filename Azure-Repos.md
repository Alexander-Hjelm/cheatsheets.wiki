# Troubleshooting

## git push asks for a password

Use a PAT

## Pushing to Azure repos always yields: "Fatal: the remote end hung up unexpectedly"

Use SSH instead of HTTPS

## SSH Access does not work
`ssh: connect to host tfs.sogeti.se port 22: Connection timed out
fatal: Could not read from remote repository.
`

Likely port 22 is disabled on the target server.
Push the repo to another AzDo instance, an Import the repo to the target AzDo. You need to input your email and a PAT as credentials.