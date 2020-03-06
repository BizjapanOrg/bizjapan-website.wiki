# How to initially commit to a new branch

Save the newest code from the file server(or, Github).
`git pull -u origin master`

> From next time, you can just do this.
`git pull`

Fix conflict on your favorite editor. 

Let's commit to a new branch! 
```
git checkout -b "Any name of a branch you want to create"
git add -A
git commit -m "Any commit message"
git push origin "The branch name you want to commit to"
```

You have to send a pull request to let the administrator(or your project leader) know your task is done.
How? It uses GUI and it's easy when you learn it!
[Creating a pull request
](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

Wait until your merge request is accepted. Well done! You have officially confirmed your initial commit🎉

# Tips when you FAIL

Undo commit, also undo your local changes.
```
git reset --hard
```

Undo commit, don't undo your local changes.
```
git reset --soft
```