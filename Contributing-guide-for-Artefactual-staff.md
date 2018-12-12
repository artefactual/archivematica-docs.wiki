The workflow for Artefactual staff is similar to that of any other user, with some additional permissions granted. You will need to **talk to an Artefactual sysadmin to get read-write permission for the archivematica-docs repo**. You'll also need to be a member of the [Artefactual GitHub organization](https://github.com/orgs/artefactual/people). Once you have done those two things, you are ready to start editing the documentation!

The Archivematica documentation lives in two repositories:

* https://github.com/artefactual/archivematica-docs
* https://github.com/artefactual/archivematica-storage-service-docs

# Table of contents

* [Resources](#resources)

* [Create an issue](#create-an-issue) - create an issue that describes a problem in the documentation so that you or someone else can fix it later.

* [Set up your edit environment](#set-up-your-edit-environment) - get access to the documentation so that you can make changes.

* [Make a minor change](#make-a-minor-change) - fix a typo, formatting issue, or other small change directly without going through the PR and review process.

* [Make a major change](#make-a-major-change) - create an issue that describes a problem in the documentation, make the necessary changes in a branch, submit a pull request for review, and then merge your change into the main repository.

  * [Rebase your branch](#rebase-your-branch)
  * [Squash your commits](#squash-your-commits)

* [Review a pull request](#review-a-pull-request) - look at someone else's proposed changes and provide feedback.

* [Merge a community PR](#merge-a-community-pr)

# Resources

Before contributing to the documentation, please read the following pages:
* [Technical details about the Archivematica documentation](https://github.com/artefactual/archivematica-docs/wiki/Technical-details)
* [Style guide](https://github.com/artefactual/archivematica-docs/wiki/Style-guide)

You may also find these pages helpful:

* [reStructuredText Primer](http://www.sphinx-doc.org/en/stable/rest.html)
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

# Create an issue

If you notice a problem in the documentation, start by filing an issue in the [Archivematica Issues repository](https://github.com/archivematica/Issues/issues) with as much detail about the issue as possible.

To create an issue:

1. Go to the [Archivematica Issues repository](https://github.com/archivematica/Issues).
2. Click **New issue** and select the *Documentation report template*.
3. Give your issue a descriptive title. If your issue describes an error in the documentation, start the title with the word "Problem", followed by a semicolon and a space. For example, [issue 66](https://github.com/artefactual/archivematica-docs/issues/66) is titled "Problem: docs do not indicate new silent AIP compression behaviour", indicating that there is an issue in the documentation that needs to be solved. This convention is subjective; general suggestions for improvements to the documentations can omit the "Problem" prefix.
4. Fill out the body of the issue as per the issue template.
5. Label your issue with the `Type: Documentation` label.

An example of a good issue from the Archivematica Issues repository is [issue #267](https://github.com/archivematica/Issues/issues/267).

# Set up your edit environment

Artefactual staff generally edit the documentation locally using a text editor on our computers, so that we can use Sphinx's HTML document generator to inspect the results and look for errors. This is ideal for big changes to the docs, but has more overhead to set up. See [local environment](#local-environment) for more information.

Alternately, you can make your changes from within the GitHub user interface. This is more user-friendly and easier to set up, and is perfect for small changes. See [use GitHub](#use-github) for more information.

## Local environment

1. In your terminal, install [pip](https://pip.pypa.io/en/stable/installing/): `sudo apt-get install python-pip`

2. Install [Sphinx](http://www.sphinx-doc.org/en/stable/install.html): `sudo pip install -U Sphinx`

3. Locate the clone link by going to the URL of the repository (i.e. https://github.com/artefactual/archivematica-docs), clicking on **Clone or download**, and copying the URL. Ensure that you are cloning with SSH, not HTTPS. In this case, the SSH URL is `git@github.com:artefactual/archivematica-docs.git`

4. Change directories to the location where you want your local copy of the documentation to live (i.e. your Documents directory): `cd ~/Documents`

4. Clone the repository to create a local copy of the documentation: `git clone git@[gitolite-url]:archivematica-docs.git`

5. Run `git pull --rebase` to make sure that your local copy of the documentation is properly connected to the remote copy on GitHub.

Once you've completed the above steps, you're ready to start editing the documentation.

Note: `git pull --rebase` ensures that your local copy of the documentation is up to date with changes to the remote copy on GitHub. For example, if another Artefactualite makes a change, you want to make sure that their changes are represented in your version of the docs. Run `git pull --rebase` regularly!

## Use GitHub



# Make a minor change

Minor changes fix things like typos, formatting, or clarity. Generally speaking, there's no need for someone else to review these changes, and it's not necessary to create an accompanying Github issue.

1. First, ensure that you have followed the instructions to [set up a local edit environment](#set-up-a-local-edit-environment).
2. To see all branches, use `git branch -a`. Check out the branch you want to work on with `git checkout <branch>`, i.e. `git checkout 1.7`
3. Run `git pull --rebase` to ensure that you have the most recent version of the documentation code.
4. Change the RST files as needed.
5. `git add -A` will add all of the changed files, or you can choose a specific file by using `git add /path/to/file.rst`
6. Add a short commit message (50 characters or fewer) with `git commit -m “My message here.”`
7. Push the changes directly to the repository with `git push`

Changes should appear on the documentation website within a few hours.

# Make a major change

## Terminology

* Local branch: the branch of the documentation that you create on your computer, where you make your changes.
* Remote branch: a copy of your local branch that has been pushed to GitHub
* Main branch: the version of the documentation that you are going to merge your changes into (in the documentation repository, these are named 1.6, 1.7, etc.)

## Steps

Major changes are things like documenting a new feature, adding or reorganizing a page, or substantially changing existing content. The review process ensures that someone else verifies the documentation before it is published. It's good practice (though not strictly enforced) to create an issue that you can link to before you start making major changes.

1. First, ensure that you have followed the instructions to [set up a local edit environment](#set-up-a-local-edit-environment).

2. Create your local branch:
* Run `git pull --rebase` to ensure that you have the most recent version of the documentation code.
* Create a new local branch with `git checkout -b dev/whatever`, where dev/whatever is the name of the local branch.
  * Start your branch name with `dev/` to indicate that this is a development branch - that is, a temporary branch where work is being done. The name should reflect an identified problem. If it relates to an issue, reflect the issue number by calling it something like dev/issue-43-fix-mcp-links.

3. Set the upstream branch:
* See all upstream branches with `git ls-remote`
* Set upstream branch with `git branch --set-upstream-to=origin/<branch> dev/whatever`, replacing <branch> with the name of the branch that you want to fold your changes into (i.e. origin/master, origin/1.7).
* Check that branch is tracking properly by doing `git pull --rebase` - you should get an “up to date” message.

4. Make your changes:
* Make the changes to your branch by editing the .rst files.
* Make sure to run `make clean html` to ensure there are no formatting or crosslink errors.

5. Create a commit:
* `git status -s` shows which files have been changed.
* `git add -A` will add all of the changed files, or you can choose a specific file by using `git add path/to/file.rst`
* There are two ways to add a commit message:
  * For a short message (50 characters or fewer), use the -m flag followed by your message in parentheses - `git commit -m "This is my commit message"`
  * For a longer message, entering `git commit` will take you to an editor where you can add more information, including multi-line and formatted text. Save your changes and exit the editor.
    * In GNU nano: `ctrl+o`, `enter`, `ctrl+x`
    * In vi/vim: `esc`, `:wq`

6. Push your changes:
* `git push -u origin dev/whatever` will send your changes to Github, where they can be reviewed.

7. Create a pull request:
* Go to the project in Github and click on **Pull requests**, then **New pull request**
* The base branch should be the version of the docs that you want to merge your changes into (i.e. 1.7). The compare branch should be the branch that you just pushed (i.e. dev/whatever).
* Add yourself as assignee, select reviewers, and add any labels or milestones that you need.
* Complete PR

8. Wait for someone to [review your pull request](#review-a-pull-request).
* Based on their feedback, you might need to make more changes. Simply make your changes, then repeat steps 4 and 5 above. The new commits will be added to the PR.

9. Merge your pull request:
* **Do not use the merge button in the interface!** Currently, this has to be done from the command line.
* Check out the branch that you are merging the commits into (i.e. `git checkout 1.8`)
* Merge the commits using `git merge --ff-only dev/whatever`. `--ff-only` ensures that the commits are merged one after another, not on top of each other.
* `git log -1` shows the last commit so that you can be sure that you're merging the right stuff. If your merge contains more than one commit, you may want to change the integer in the command to see all your commits, i.e. `git log -3`.
* `git push` pushes the changes to the remote branch.
* The PR should now have the status of merged in the UI (it’s purple!).

10. Clean up:
* Make sure that your work has been merged properly before you delete anything!
* Delete the remote branch with `git push origin --delete dev/whatever`
* Delete the branch on your computer with `git branch -D dev/whatever`
* Close the issue, if there was one.

Changes should appear on the documentation website within a few hours.

## Rebase your branch

Sometimes there's a gap between pushing your branch up to Github and merging it into the main repository. During this time someone else might merge their changes to the main branch - meaning that your local branch isn't up to date. Worry not! It's easy to rebase your branch to include their work.

The instructions below use 1.7 for the main branch; replace 1.7 with whatever branch you are merging your changes into.

1. From the terminal, check out the main branch: `git checkout 1.7`
2. Pull down the changes into the main branch: `git pull --rebase`
3. Now check out your local branch again: `git checkout dev/issue-85-add-readme`
4. Rebase your local branch to pull in new changes: `git rebase 1.7`. You might have conflicts at this point! How you deal with them will depend on your setup. If you are using Atom.io as your text editor, opening the affected pages will give you a graphical interface to resolve conflicts.
5. Once the conflicts are all resolves, push your changes to the remote branch: `git push -f`

## Squash your commits

If your pull request includes many small commits, it's good practice to squash them into one big commit for the hygiene of the repository. To squash your commits, follow these steps after pushing all your changes to the remote branch but before merging your changes into the main branch.

This is optional. Proceed with caution!

1. Check out your local branch
2. Run `git rebase -i HEAD~8`. This will display a list like this:

   ```
   pick 6b3cd38 Issue 954 update ubuntu firewall instructions
   pick 636c4b3 Issue 954 incorporating edits to Ubuntu install instructions
   pick 23c5ac7 Add outline of AtoM DIP Upload process
   pick 42d49a1 Remove 'Interface options' from docs in Admin tab, #98
   pick 331d2a3 Minor update to CentOS install instructions
   pick b40014f first pass at a README for the docs
   pick cac51ff Fixed some typos!
   pick 11ed62d Fixed typos and abbreviations
   ```

   This is a list of the last 8 commits for the repository. Note that it's in reverse order - the bottom commit is the most recent one. Instead of merging three commits, two of which are minor fixes, it would be tidier to have one commit that included those fixes. To squash them together, you'll need to decide which changes are minor (or fixups) - in this case, both the typo changes.

3. Hit `i` to enter edit mode. Change the word "pick" to "fixup" for both of the minor changes, so that the list looks like this:

   ```
   pick 6b3cd38 Issue 954 update ubuntu firewall instructions
   pick 636c4b3 Issue 954 incorporating edits to Ubuntu install instructions
   pick 23c5ac7 Add outline of AtoM DIP Upload process
   pick 42d49a1 Remove 'Interface options' from docs in Admin tab, #98
   pick 331d2a3 Minor update to CentOS install instructions
   pick b40014f first pass at a README for the docs
   fixup cac51ff Fixed some typos!
   fixup 11ed62d Fixed typos and abbreviations
   ```

   This will merge the two fixups into the commit above them.

4. Save your changes and exit the editor.
* In GNU nano: `ctrl+o`, `enter`, `ctrl+x`
* In vi/vim: `esc`, `:wq`

5. Now run `git log -1`. This shows your latest commit. It should be the main commit.

   ```
   commit 0ce8add48e339acdd5e1c3e2762347d1562b195f
   Author: username <email@example.com>
   Date:   Wed Mar 14 15:54:08 2018 -0700
   
       First pass at a README for the docs
   ```

6. Force push the fixed-up commit to the remote branch with `git push -f`

7. Now merge your local branch into the main branch as usual, following step 9 in the major changes section above.

# Review a pull request

1. In GitHub, find the PR you'd like to review.
2. Click on **Files changed** and then **Review changes** to comment on the documentation and/or approve the changes.
3. The original author can then merge the PR.

# Merge a community PR

After reviewing a non-Artefactual user's pull request, it can be merged by following the steps below.

1. Go to the user's Github page and get the URL of their branch.

2. In your terminal, add the user's branch: `git remote add -f name https://github.com/user/whatever.git`
* Note that `name` can be anything you want.

3. Cherry-pick the commit: `git cherry-pick 5ba3d7b`
* The numbers and letters at the end represent the unique alphanumeric hash of the commit. The first seven numbers are usually unique enough, but you can also grab the full hash by copying it from **Commit* tab of the PR.
* Note: if there are multiple commits, cherry-pick each commit into the branch, starting with the earliest. Then squash the commits following the [Squash your commits](#squash-your-commits) instructions above.

4. Push to the remote branch: `git push`. In the GitHub UI, you should see a message stating that you merged the commit with the community contributor.

5. Close the PR manually with a note on the PR thanking the contributor for their changes.