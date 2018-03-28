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

### Through the Github UI

To make changes in the Github user interface:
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

Once you've created a pull request, Artefactual staff will review it and provide feedback, if needed. Approved pull requests will be integrated by Artefactual staff and the user @qubot will close the open pull request rather than merge it, indicating that it has been merged to the master branch (which is not hosted on github).

### Using Sphinx on your local computer

[Sphinx](http://www.sphinx-doc.org/en/stable/) is a documentation generation tool. It builds documentation much like how modern software is built and so it has the ability to spot issues with the way pages have been written, for example, detecting orphaned references to other pages. 

Sphinx is executed using a local [`MakeFile`](https://github.com/artefactual/archivematica-docs/blob/1.7/Makefile) at the root directory of archivematica-docs. The `MakeFile` contains a set of directives that can be used by the [`Make`](https://en.wikipedia.org/wiki/Make_(software)) Build Automation Tool.

To see the full capabilities of the `MakeFile` you can run the following command from the terminal:

```
   $ make help`
````

And the output will look something like:

```
   archivematica@artefactual:~/git/artefactual/archivematica-docs:$ make help

   Please use `make <target>' where <target> is one of
     html       to make standalone HTML files
     dirhtml    to make HTML files named index.html in directories
     singlehtml to make a single large HTML file
     pickle     to make pickle files
     json       to make JSON files
     ...
     ...
     ...   
```
Running `$ make html` will compile the documentation and output a log:

```
   archivematica@artefactual:~/git/artefactual/archivematica-docs:$ make clean html

   rm -rf _build/*
   sphinx-build -b html -d _build/doctrees  -n . _build/html
   Running Sphinx v1.6.7
   making output directory...
   loading translations [en]... done
   loading pickled environment... not yet created
   loading intersphinx inventory from https://www.archivematica.org/docs/latest/objects.inv...
   intersphinx inventory has moved: https://www.archivematica.org/docs/latest/objects.inv -> https://www.archivematica.org/en/docs/archivematica-1.6/objects.inv
   loading intersphinx inventory from https://www.archivematica.org/docs/fpr/objects.inv...
   intersphinx inventory has moved: https://www.archivematica.org/docs/fpr/objects.inv -> https://www.archivematica.org/en/docs/fpr/objects.inv
   loading intersphinx inventory from https://www.archivematica.org/docs/storage-service-0.10/objects.inv...
   intersphinx inventory has moved: https://www.archivematica.org/docs/storage-service-0.10/objects.inv -> https://www.archivematica.org/en/docs/storage-service-0.10/objects.inv
   loading intersphinx inventory from https://www.accesstomemory.org/docs/latest/objects.inv...
   intersphinx inventory has moved: https://www.accesstomemory.org/docs/latest/objects.inv -> https://www.accesstomemory.org/en/docs/2.4/objects.inv
   building [mo]: targets for 0 po files that are out of date
   building [html]: targets for 46 source files that are out of date
   updating environment: 46 added, 0 changed, 0 removed
   reading sources... [100%] user-manual/translations/translations                                                                                                          
   looking for now-outdated files... none found
   pickling environment... done
   checking consistency... done
   preparing documents... done
   writing output... [100%] user-manual/translations/translations                                                                                                           
   generating indices... genindex
   writing additional pages... search
   copying images... [100%] user-manual/access/images/metadata_only_atom_2.png                                                                                              
   copying static files... done
   copying extra files... done
   dumping search index in English (code: en) ... done
   dumping object inventory... done
   build succeeded.

   Build finished. The HTML pages are in _build/html.
```

The output  will be accessible from the `_build/html` folder. 

Two commands of significance to the user are:

* `$ make clean html` will clear the `_build/html` folder which guarantees your documentation changes show up immediately on browser refresh. This can be useful if you do not see your changes after editing a page.
* `$ make dummy` will perform all the Sphinx checks without building and outputting the HTML. This can be useful for testing your work as you go before outputting the HTML to look at in more detail. 