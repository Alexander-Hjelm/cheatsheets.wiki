https://www.scrum-tips.com/agile/migrate-from-tfvc-to-git/
- Requires Windows and Visual Studio

First do:
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"



Command:
`git tfs clone https://tfs.sogeti.se/DefaultCollection/ $/Sveaskog.Entreprenorsfakturering/Src/Dev/Sveaskog.EF --export --export-work-item-mapping=C:\temp\wi-map.txt`

## Work item mapping

Use this python script to generate the work item  mapping file

```python
out=[]
for i in range(1, 1000000):
    out.append(str(i)+"|"+str(i) + "\n")
f = open("wi-map.txt", "a")
f.writelines(out)
f.close()
```

## Troubleshooting

```
warning: git-tfs was unable to find the root changeset (ie the last common commit) between the branch '$/Sveaskog.Entreprenorsfakturering/Src/Dev/Sveaskog.EF-Patch' and its parent branch '$/Sveaskog.Entreprenorsfakturering/Src/Dev/Old branch/Sveaskog.EF-SP'.
(Any help to add support of this special case is welcomed! Open an issue on https://github.com/git-tfs/git-tfs/issues )

To be able to continue to fetch the changesets from Tfs,
please enter the root changeset id between the branch '$/Sveaskog.Entreprenorsfakturering/Src/Dev/Sveaskog.EF-Patch'
 and its parent branch '$/Sveaskog.Entreprenorsfakturering/Src/Dev/Old branch/Sveaskog.EF-SP' by analysing the Tfs history...
```

Enter the parent branch in TFS repos and find the last changeset id before branching off into the child branch.

## labels to tags

cd into the new git repo and do `git tfs labels`. Wait for a few minutes.

## Push to remote

Do it in 2 steps

- `git push -u origin --all`
- `git push -u origin --tags`

### Additional troubleshooting

https://github.com/Alexander-Hjelm/cheatsheets/wiki/Azure-Repos