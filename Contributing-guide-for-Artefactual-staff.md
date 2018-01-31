Before contributing to the documentation, please read the following pages:
* [Technical details about the Archivematica documentation](https://github.com/artefactual/archivematica-docs/wiki/Technical-details)
* [Contribution standards](https://github.com/artefactual/archivematica-docs/wiki/Contribution-standards)

You will also need to talk to an Artefactual sysadmin to get read-write permission for the archivematica-docs repo and the gitolite server.

The workflow for Artefactual staff is similar to that of any other user, with some additional permissions granted.

1. **Create an issue** - create an issue that describes a problem in the documentation so that you or someone else can fix it later.

2. **Create a pull request** - create an issue that describes a problem in the documentation, make the necessary changes in a branch, submit a pull request for review, and then merge your change into the main repository.

3. **Review a pull request** - look at someone else's proposed changes and provide feedback.

4. **Push a small change** - fix a typo, formatting issue, or other small change directly without going through the PR and review process.

Below are general instructions on how to contribute to the documentation.

# General resources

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
2. Click **Create new issue**

# Create a PR