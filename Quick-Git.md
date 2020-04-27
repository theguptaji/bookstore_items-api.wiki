Handy Git wiki!

## Squash commits (after pushing to remote)
* Here N is the number of commits following Head you want to squash
* `r` is for rewording commit, `f` is for fixup without affecting the code
```
git rebase -i origin/master~N master
git push origin +master
```

## Work with commits 
```
git log
git log --oneline
```

## For release
```
git tag v1.0.0
git push origin 1.0.0
```

## Actions and packages
* Make a `.yml` file inside `.github/workflows`
```
name: Publish Docker
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - name: Publish to Registry
      uses: elgohr/Publish-Docker-Github-Action@master
      with:
        name: theguptaji/bookstore_items-api/items-api
        username: ${{ github.actor }}
        password: ${{secrets.GITHUB_TOKEN}}
        registry: docker.pkg.github.com
```