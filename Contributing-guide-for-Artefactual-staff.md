The workflow for Artefactual staff is similar to that of any other user, with some additional permissions granted. You will need to talk to an Artefactual sysadmin to get read-write permission for the archivematica-docs repo and the gitolite server.

Artefactual staff usually do the following things:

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
2. Click **New issue**

# Make a minor change

# Make a major change

If you are going to fix something in the documentation,

Create a branch and push
git checkout -b dev/whatever - this will create a new local branch, the name should reflect an identified problem (if it relates to an issue, call it something like dev/issue-43-fix-mcp-links)
Set upstream branch
See all upstream branches with git ls-remote
Set upstream branch with git branch --set-upstream-to=origin/<branch> dev/whatever, replacing <branch> with the name of the branch (i.e. origin/master, origin/1.7)
Check that branch is tracking properly by doing git pull --rebase - you should get an “up to date” message
Make your changes
If docs, make clean html to ensure there are no formatting or crosslink errors
git status -s - show which files have changed
git add -A (or specific file)
git commit
Using the -m flag will allow you to enter a short message; if you want to add a longer message, use git commit to get an editor where you can add more/multi-line, etc.
When you’re done, hit ctrl+o - enter - ctrl+x
Note the keywords 
See https://chris.beams.io/posts/git-commit/ for how to write a nice commit message
git push -u origin dev/whatever
