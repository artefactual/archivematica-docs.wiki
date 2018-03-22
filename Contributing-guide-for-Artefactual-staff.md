The workflow for Artefactual staff is similar to that of any other user, with some additional permissions granted. You will need to talk to an Artefactual sysadmin to get read-write permission for the archivematica-docs repo and the gitolite server.

There are a few different things that staff do to add to the documentation:

* [Create an issue](#create-an-issue) - create an issue that describes a problem in the documentation so that you or someone else can fix it later.

* [Make a minor change](#make-a-minor-change) - fix a typo, formatting issue, or other small change directly without going through the PR and review process.

* [Make a major change](#make-a-major-change) - create an issue that describes a problem in the documentation, make the necessary changes in a branch, submit a pull request for review, and then merge your change into the main repository.

* [Review a pull request](#review-a-pull-request) - look at someone else's proposed changes and provide feedback.

# Resources

Before contributing to the documentation, please read the following pages:
* [Technical details about the Archivematica documentation](https://github.com/artefactual/archivematica-docs/wiki/Technical-details)
* [Style guide](https://github.com/artefactual/archivematica-docs/wiki/Style-guide)

You may also find these pages helpful:

* [reStructuredText Primer](http://www.sphinx-doc.org/en/stable/rest.html)
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

# Create an issue

If you notice a problem in the documentation, start by filing an issue in the code repository with as much detail about the issue as possible.

Give your issue a descriptive title. If your issue describes an error in the documentation, start the title with the word "Problem", followed by a semicolon and a space. For example, [issue 66](https://github.com/artefactual/archivematica-docs/issues/66) is titled "Problem: docs do not indicate new silent AIP compression behaviour", indicating that there is an issue in the documentation that needs to be solved. This convention is subjective; general suggestions for improvements to the documentations can omit the "Problem" prefix.

The body of the issue should mention, at a minimum:

* The page (and section, if possible) where the problem occurs.
* The version of the documentation you are consulting.
* A proposed solution.

A good example from the archivematica-docs repository is [issue #57](https://github.com/artefactual/archivematica-docs/issues/57).

To create an issue:

1. Go to the [issues page](https://github.com/artefactual/archivematica-docs/issues) of the archivematica-docs repository.
2. Click **New issue**.

# Make a minor change

Minor changes fix things like typos, formatting, or clarity. Generally speaking, there's no need for someone else to review these changes, and it's not necessary to create an accompanying Github issue.

1. To see all branches, use `git branch -a`. Check out the branch you want to work on with `git checkout <branch>`, i.e. `git checkout 1.7`.
2. Run `git pull --rebase` to ensure that you have the most recent version of the documentation code.
3. Change the RST files as needed.
4. `git add -A` will add all of the changed files, or you can choose a specific file by using `git add /path/to/file.rst`.
5. Add a short commit message (50 characters or fewer) with `git commit -m “My message here.”`.
6. Push the changes directly to the repository with `git push`.

Changes should appear on the documentation website within a few hours.

# Make a major change

Major changes are things like documenting a new feature, adding or reorganizing a page, or substantially changing existing content. The review process ensures that someone else verifies the documentation before it is published. It's good practice (though not strictly enforced) to create an issue that you can link to before you start making major changes.

1. Create your local branch:
* Run `git pull --rebase` to ensure that you have the most recent version of the documentation code.
* Create a new local branch with `git checkout -b dev/whatever`, where dev/whatever is the name of the local branch.
  * Start your branch name with `dev/` to indicate that this is a development branch - that is, a temporary branch where work is being done. The name should reflect an identified problem. If it relates to an issue, reflect the issue number by calling it something like dev/issue-43-fix-mcp-links.

2. Set the upstream branch:
* See all upstream branches with `git ls-remote`.
* Set upstream branch with `git branch --set-upstream-to=origin/<branch> dev/whatever`, replacing <branch> with the name of the branch that you want to fold your changes into (i.e. origin/master, origin/1.7).
* Check that branch is tracking properly by doing `git pull --rebase` - you should get an “up to date” message.

3. Make your changes:
* Make the changes to your branch by editing the .rst files.
* Make sure to run `make clean html` to ensure there are no formatting or crosslink errors.

4. Create a commit:
* `git status -s` shows which files have been changed.
* `git add -A` will add all of the changed files, or you can choose a specific file by using `git add path/to/file.rst`.
* There are two ways to add a commit message:
  * For a short message (50 characters or fewer), use the -m flag followed by your message in parentheses - `git commit -m` "This is my commit message"
  * For a longer message, entering `git commit` will take you to an editor where you can add more information, including multi-line and formatted text. Writing-out and escaping the editor will depend on your system. For Linux, hit ctrl+o, then enter, then ctrl+x.

5. Push your changes:
* `git push -u origin dev/whatever` will send your changes to Github, where they can be reviewed.

6. Create a pull request:
* Go to the project in Github and click on **Pull requests**, then **New pull request**
* The base branch should be the version of the docs that you want to merge your changes into (i.e. 1.7). The compare branch should be the branch that you just pushed (i.e. dev/whatever).
* Add yourself as assignee, select reviewers, and add any labels or milestones that you need.
* Complete PR

7. Wait for someone to [review your pull request](#review-a-pull-request).
* Based on their feedback, you might need to make more changes. Simply make your changes, then repeat steps 4 and 5 above. The new commits will be added to the PR.

8. Merge your pull request:
* **Do not use the merge button in the interface!** Currently, this has to be done from the command line.
* Check out the branch that you are merging the commits into (i.e. 1.7)
* Merge the commits using `git merge --ff-only dev/whatever`. `--ff-only` ensures that the commits are merged one after another, not on top of each other.
* `git log` shows the commit log so that you can be sure that you're merged the right stuff .
* `git push` pushes the changes to the remote branch.
* The PR should now have the status of merged in the UI (it’s purple!).

9. Clean up:
* Make sure that your work has been merged properly before you delete anything!
* Delete the remote branch with `git push origin --delete dev/whatever`.
* Delete the branch on your computer with `git branch -D dev/whatever`.
* Close the issue, if there was one.

Changes should appear on the documentation website within a few hours.

## Rebase your branch

Sometimes there's a gap between pushing your branch up to Github and merging it into the main repository. During this time someone else might merge their changes to the main repository - meaning that the branch you were working on isn't up to date. Worry not! It's easy to rebase your branch to include their work.

The instructions below use 1.7 for the main documentation branch; replace 1.7 with whatever branch you are merging your changes into.

1. From the terminal, check out the main branch: `git checkout 1.7`
2. Pull down the changes into the main branch: `git pull --rebase`
3. Now check out your local branch again: `git checkout dev/issue-85-add-readme`
4. Rebase your local branch to pull : `git rebase 1.7`
5. Push your changes to the remote branch: `git push -f`

# Review a pull request

* In Github, find the PR you'd like to review.
* Click on **Files changed** and then **Review changes** to comment on the documentation and/or approve the changes.
* The original author can then merge the PR.