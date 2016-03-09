First off make sure you read up on [rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough).

The workflow is similar to [what we are used to](https://github.com/reelmetrics/rm-rails/blob/develop/RULES_OF_ENGAGEMENT.md) but adds a few steps.
If at all possible try not to push your branch to origin as this will require you to do a force push later on.

```sh
$ git checkout develop
$ git pull
$ git checkout -b task/RM-1000_Some_Feature_Branch
```

Make your changes. When you are finished make sure your develop branch is up-to-date.

```sh
$ git checkout develop
$ git pull
$ git checkout task/RM-1000_Some_Feature_Branch
```

Then start an interactive rebase.

```sh
$ git rebase -i develop
```

This will open up your favourite editor which will allow you to modify your commits.
The idea is that you want your commits to be as meaningful as possible, if you believe certain commits could be merged into one commit use squash.

```
pick 42c3b27 RM-1000 Awesome new feature
pick 47c8d53 RM-1000 Fixed some style violations.
pick b53551c RM-1000 Performance improvements.
pick ec10d64 RM-1000 Disable minitest when running cucumber.
pick e85d671 RM-1000 Added env vars to example.
pick f25234a RM-1000 Should this really be here.
```

Commits that are being squashed will be squashed into the commit above it.
Therefore you have to make sure to the commits you want to squash are grouped under the commit you want to squash them into.

It is also advised to when you move commits you keep them in the same chronological order. This way you reduce the chance for conflicts.
You also have to option to completely remove the commit from your branch by removing the line. But of course be careful!

```
pick 42c3b27 RM-1000 Awesome new feature
s ec10d64 RM-1000 Disable minitest when running cucumber.
s e85d671 RM-1000 Added env vars to example.
pick 47c8d53 RM-1000 Fixed some style violations.
pick b53551c RM-1000 Performance improvements.
```

After closing the editor you will get the option to rewrite the commit message for each commit you are going to `pick`.
Make sure your commit messages still make sense.

Its possible that while rebasing a conflict occurs. When that happens do a `$ git status` to see which files it concerns.
When you have fixed the conflicts stage the files with `$ git add some_file.rb`.
After that you can continue the rebase with `$ git rebase --continue`.

Should you have already pushed your branch to origin you will have to force push your branch.

**Use with caution!**

```sh
$ git push --force
```

If not you will need to push your branch to origin.

```sh
$ git push -u origin task/RM-1000_Some_Feature_Branch
```

Its possible that you still want to do some more work on the branch and rebase again. When that happens you can rebase from the commit just before the one you want to change.

So in this case say that I want to squash `6191f53` into `42c3b27`.

```sh
$ git rebase -i 42c3b27dd3f8447c4c7f7ac6d616ecbf78dddbf3
$ git push --force
```