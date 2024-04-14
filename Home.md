Welcome to the git-cherry-pick wiki!

Helps to cherry pick using pull request number
### Setup

1. Using go install command (you need to add source code)
```bash
go install
```

2. Using compiled version (only for linux). Export binary file to path
```bash
export PATH="$PATH:`pwd`/git-cherry-pick"
```



### How to use

1. Provide pr number through CLI
```bash
git-cherry-pick 233 245 236 456
```

2. Provide pr number through file, pr number should be spearated by line number
```bash
git-cherry-pick -f pr.txt
```