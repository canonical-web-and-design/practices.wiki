I am a bit concerned with this document that it will make people feel like they *have to* spend a lot of effort tidying commits, and I do agree that this is not worth spending a lot of time on.

Having said that, I do think this is a *little* blaze:

> Keeping commit history clean with always valuable "feature" commits would require constant rebases with a sole purpose of having a clean history - history we will rarely look at.

Clean history is definitely useful. While it's true that the vast majority of history probably won't be inspected, it's also true that people very often do inspect history. I definitely do. And I also link to commits. I tell the community in bug reports e.g. "this feature was added in this commit", or I quickly skim the commits between two dates to see what happened. Or sometimes I cherry-pick commits to quickly grab functionality from other projects. Creating neat, atomic commits that describe individual features that are added is definitely not a waste of time.

So the middle ground I think it would be good to achieve with this document is to outline what would be the ideal way to create commits, but making it clear that if you find it difficult it is not a hard requirement. I *never* want PRs to be blocked because of the format of commit messages - @b-m-f please could you add something to the document to make this clear?

It would certainly be helpful if all our devs would gradually learn how to quickly and efficiently manage Git commits such that it's second nature and doesn't take them much time, but this upskilling will always be a gradual process.

## Tricks for keeping commits tidy

Having said all that, personally, I do my best to rebase commits quite regularly. It's become so second nature that I don't think it slows me down in any significant way. A few simple tricks help.

1. (I think everyone does this), frequently *rebase* (don't merge) your work on top of the latest version of the branch you're basing your work off (and ultimately merging into). Do this at every opportunity, and also ideally just before the PR is merged.
2. Try to avoid using `git commit --all` (or `git commit -a`) - you miss an opportunity to consider how your work could be logically encapsulated into separate commits, and you might easily include work in the commit that you didn't intend. Instead do `git commit {file1} {file2}`, or `git add {file1} {file2}` followed by `git commit`.
3. Try out the `git add --patch` or `git add -p` command. This allows you to interactively choose specific parts of the diff to add to the next commit. For example, if you did one thing at the top of the file and another at the bottom, that achieve two different things, you can stage just the top part for the first commit, and then the bottom part for the second.
4. Make frequent use of `git commit --amend --no-edit`. If you do new work that could simply fit into the previous commit, just do `git add {changed files}` followed by `git commit --amend --no-edit`
4. Make frequent use of interactive rebasing to reorder commits (@tbille showed me this trick, I didn't know it before). Since this is fairly involved, I'll explain it below:

### Interactive rebasing

Let's say:

1. You do some work in `users.js` and you commit it with "Improve user logic"
2. You do some work in `README.md` and you commit it with "Explain user logic better in README"
3. Now you realise you need another fix to your `users.js` work. You want it to be added to the "Improve user logic" commit, so do this:

``` bash
$ git add users.js
$ git commit -m '... to be rebased'
$ git rebase -i HEAD^^^  # Interactively rebase the last 3 commits
```

This will open an editor with this contents:

```
pick 239d4c3 Improve user logic
pick adc7c21 Explain user logic better in README
pick fd4f81b ... to be rebased
```

Now if I reorder my commits to move line 3 to line 2, and replace "pick" with "squash" (or simply "s"), then it will "squash" the "... to be rebased" commit into the "Improve user logic" one:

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

But in this case I probably just want to delete the second message. Save and exit, and voila:

``` bash
$ git log
commit b87706ed594c983841857b51923e499988760d41 (HEAD -> master)
Author: Robin Winslow <robin@robinwinslow.co.uk>
Date:   Fri Dec 7 11:05:54 2018 +0000

    Explain user logic better in README

commit da1e9d47073cdc3bf86d3658b2e020c7e37292c0
Author: Robin Winslow <robin@robinwinslow.co.uk>
Date:   Fri Dec 7 11:05:40 2018 +0000

    Improve user logic
```

This process might seem complicated, but once you've done it a couple of times, you'll see that it actually doesn't take long. It probably takes me usually about 15-20 seconds.

There are of course some cases where commits can't be neatly re-ordered (although fewer than you'd think). In these cases, after you perform your interactive rebase, you'll get a conflict which you'll have to resolve in the normal way. You'll quickly get a feel for which commits can be reordered and which can't, and if you think it's going to be too much trouble, just don't bother starting. Or `git rebase --abort`.