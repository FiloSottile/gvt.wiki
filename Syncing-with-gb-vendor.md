The file locations are different in gvt, so it's very hard to just cherry pick commits. Here's how to get a list of relevant commits and apply them.

Given the latest synced commit hash as $LATEST:

```
git lg $LATEST..origin/master -- vendor cmd/gb-vendor
git diff $LATEST origin/master -- vendor cmd/gb-vendor
```

> The latest synced commit is c057f8ce

Once you have a commit you want to import:

```
(cd $GOPATH/src/github.com/constabulary/gb && git show $COMMIT -- vendor) | (cd gbvendor && patch -p2)
(cd $GOPATH/src/github.com/constabulary/gb && git show $COMMIT -- cmd/gb-vendor) | patch -p2
```