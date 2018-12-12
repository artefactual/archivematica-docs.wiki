Before contributing to the documentation, please read the following pages:
* [Technical details about the Archivematica documentation](https://github.com/artefactual/archivematica-docs/wiki/Technical-details)
* [Style guide](https://github.com/artefactual/archivematica-docs/wiki/Style-guide)

There are two ways to contribute to the Archivematica documentation:

1. **Create an issue** - you notice a problem in the documentation and create an issue that describes it so that someone else can fix it.

2. **Create a pull request** - you notice a problem in the documentation, create an issue that describes it, make the necessary changes in a branch or fork of the documentation, and submit a pull request for review.

Below are general instructions on how to contribute to the documentation.

## General resources

* [reStructuredText Primer](http://www.sphinx-doc.org/en/stable/rest.html)
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

## Create an issue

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

## Create a PR

All community members are welcome to propose changes to the Archivematica documentation by creating a pull request in GitHub. Artefactual staff will review your changes for content and style and may require changes before it can be merged into the documentation code.

1. Find the .rst file that you want to edit. If you wanted to edit the [Administrator FAQ](https://www.archivematica.org/en/docs/archivematica-1.7/admin-manual/maintenance/maintenance/#admin-faq), for example, you would navigate to [archivematica-docs/admin-manual/maintenance/maintenance.rst](https://github.com/artefactual/archivematica-docs/blob/1.7/admin-manual/maintenance/maintenance.rst), which contains the FAQ.
2. Click on the pencil icon to edit the file. When the editor opens, a blue box at the top of the page will read: 
> You’re editing a file in a project you don’t have write access to. We’ve created a fork of this project for you to commit your proposed changes to. Submitting a change to this file will write it to a new branch in your fork, so you can send a pull request.
3. Make your desired changes. Please remember to consult the [style guide](https://github.com/artefactual/archivematica-docs/wiki/Style-guide) before you write.
4. Include a [commit message](https://github.com/artefactual/archivematica-docs/wiki/Style-guide#3-commit-messages) explaining the rationale behind your changes.
5. Click on **Propose file change**
6. You'll be taken to a page where you can compare changes and start a pull request. At the top of the page, ensure that the following information is correct:
   * Base fork: artefactual/archivematica-docs
   * Base: Branch of the documentation that you want to edit (e.g. 1.7).
   * Head fork: your-username/archivematica-docs
   * Compare: The branch place you made your edits. Often this is given a default name like *patch-1*.
7. Click on **Create pull request** to submit your changes.