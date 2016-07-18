## How to remove a commit that is already pushed to Github

For example, commit 7f6d03 was before the 2 wrongful commits.

```

git reset 7f6d03 --hard
git push origin -f
```

[Reference](http://samwize.com/2014/01/15/how-to-remove-a-commit-that-is-already-pushed-to-github/)