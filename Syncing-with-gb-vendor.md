> The latest synced commit is c057f8ce

Given the latest synced commit hash as $LATEST

```
git lg $LATEST..origin/master -- vendor cmd/gb-vendor/
git diff $LATEST origin/master -- vendor cmd/gb-vendor/
```