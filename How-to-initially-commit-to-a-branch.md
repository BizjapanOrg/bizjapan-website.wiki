# How to initially commit to a branch

`git pull -u origin master`

From next time, you can just `git pull`

Fix conflict on your favorite editor. 

```
git checkout -b "Any name of a branch you want to create"
git add -A
git commit -m "Any commit message"
git push origin "The branch name you want to commit to"
```

pull request
![PULL REQUEST](https://gyazo.com/1b8f27aebe1a5b4ea4e7ce503a667ff1)

Wait until your merge request is accepted.

# Tips when you FAIL

Undo commit, also undo your local changes.
`git reset --hard`

Undo commit, don't undo your local changes.
`git reset --soft`