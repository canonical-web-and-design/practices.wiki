
*Ported from [a discussion in PR #138](https://github.com/canonical-webteam/practices/pull/138#discussion_r239774945).*

**This content is now presented as a blog post here: https://blog.ubuntu.com/2018/12/12/tricks-for-keeping-a-tidy-git-commit-history**

---

It's best to make an effort to keep a clear and tidy history of commit messages in our feature branches. Here are a few basic tricks that may be helpful for keeping your commit history in order:

1. Frequently [rebase](https://git-scm.com/docs/git-rebase) (don't merge) your work on top of the latest version of the branch you're basing your work off (and ultimately merging into) - e.g. `git rebase master`. Do this at every opportunity, and also ideally just before the PR is merged.
2. Try to avoid using `git commit --all` (or `git commit -a`) - you miss an opportunity to consider how your work could be logically encapsulated into separate commits, and you might easily include work in the commit that you didn't intend. Instead do `git commit {file1} {file2}`, or `git add {file1} {file2}` followed by `git commit`.
3. Try out the `git add --patch` or `git add -p` command. This allows you to interactively choose specific parts of the diff to add to the next commit. For example, if you did one thing at the top of the file and another at the bottom, that achieve two different things, you can stage just the top part for the first commit, and then the bottom part for the second.
4. Make frequent use of `git commit --amend --no-edit`. If you do new work that could simply fit into the previous commit, just do `git add {changed files}` followed by `git commit --amend --no-edit`
5. Make frequent use of [interactive rebasing](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History#_changing_multiple) to reorder commits - explained below:

### Reordering commits with interactive rebasing

Let's say:

1. You do some work in `users.js` and you commit it with "Improve user logic"
2. You do some work in `README.md` and you commit it with "Explain user logic better in README"
3. Now you realise you need another fix to your `users.js` work. You want it to be added to the "Improve user logic" commit, so do this:

``` bash
$ git add users.js
$ git commit -m '... to be rebased'
$ git rebase -i HEAD~3  # Interactively rebase the last 3 commits
```

This will open an editor with this contents:

```
pick 239d4c3 Improve user logic
pick adc7c21 Explain user logic better in README
pick fd4f81b ... to be rebased
```

Now if we reorder our commits to move line 3 to line 2, and replace "pick" with "squash" (or simply "s"), then it will "squash" the "... to be rebased" commit into the "Improve user logic" one:

```
pick 239d4c3 Improve user logic
squash fd4f81b ... to be rebased
pick adc7c21 Explain user logic better in README
```

Save and exit, and then it will open another editor to ask you what you want the new commit message for the new squashed commit to be:

```
# This is a combination of 2 commits.
# This is the 1st commit message:

Improve user logic

# This is the commit message #2:

... to be rebased
```

In this case we should just delete the second message, save and exit, and voila:

``` bash
$ git log
commit b87706ed594c983841857b51923e499988760d41 (HEAD -> master)
Author: Cody Pendant <cody@example.com>
Date:   Fri Dec 7 11:05:54 2018 +0000

    Explain user logic better in README

commit da1e9d47073cdc3bf86d3658b2e020c7e37292c0
Author: Cody Pendant <cody@example.com>
Date:   Fri Dec 7 11:05:40 2018 +0000

    Improve user logic
```

This process might seem complicated, but once you've done it a couple of times, you'll see that it actually doesn't take long. When you get used to it it will probably only take about 15-20 seconds.

There are of course some cases where commits can't be neatly re-ordered (although fewer than you'd think). In these cases, after you perform your interactive rebase, you'll get a conflict which you'll have to resolve in the normal way. You'll quickly get a feel for which commits can be reordered and which can't, and if you think it's going to be too much trouble, just don't bother starting. Or `git rebase --abort`.

You can also use interactive rebasing to remove commits, or combine multiple commits into one.