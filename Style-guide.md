## Table of contents

1.  [Structure](#1-structure)
    * [Manuals](#manuals)
    * [Chapters](#chapters)
    * [Pages](#pages)
    * [Indexes](#indexes)
    * [Images](#images)
    * [Tables](#tables) 

1.  [Audience](#2-audience)
1.  [Writing style](#3-writing-style)
1.  [Commit messages](#4-commit-messages)
1.  [Sources](#sources)


## 1. Structure

### Manuals

The Archivematica documentation consists of three manuals:

* [Getting started](https://www.archivematica.org/en/docs/archivematica-1.7/#getting-started)
* [Administrator manual](https://www.archivematica.org/en/docs/archivematica-1.7/#administrator-manual)
* [User manual](https://www.archivematica.org/en/docs/archivematica-1.7/#user-manual)

These manuals correspond to three top-level directories in the [documentation repository](https://github.com/artefactual/archivematica-docs): [_getting-started_](https://github.com/artefactual/archivematica-docs/tree/1.7/getting-started), [_admin-manual_](https://github.com/artefactual/archivematica-docs/tree/1.7/admin-manual), and [_user-manual_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual).

The manuals are meant to be stable. Changes at this level may also require layout changes to the documentation website. New top-level directories should not be added unless there is consensus amongst Artefactual staff to make a major change.

### Chapters

Each manual contains chapters, which are represented in the repository as subdirectories within the manual. For example, the [_User manual_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual) has a chapter called [_transfer_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual/transfer). Within _Transfer_ are individual reStructuredText (reST) files, which represent pages, as well as a directory of images that are referenced in the reST files.

Chapters generally correspond to tabs in the interface (such as _Transfer_ and _Ingest_) or topics that are in some way greater than the interface (such as _Metadata_ or _Translations_). Be judicious about adding a new chapter. Most new features occur within an already-defined workflow. Here are two examples for why a new chapter was recently added:

* A new tab is added to the Archivematica dashboard. For example, when the Appraisal tab was introduced in Archivematica 1.6, a chapter titled [_appraisal_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual/appraisal) was added to the User manual as a place to record appraisal workflow instructions.
* A feature is introduced that has implications outside normal user workflows. For example, when internationalization hooks were added to the code, a chapter titled [_translations_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual/translations) was added to the User Manual as a place to put translation instructions.

Though somewhat less strictly enforced than the creation of a new manual, new chapters should only be created if there is consensus with Artefactual staff. We suggest [filing an issue](https://github.com/artefactual/archivematica-docs/issues) for discussion before you make a chapter-level change.

Chapters can contain sub-directories if needed. The [_installation and setup_](https://github.com/artefactual/archivematica-docs/tree/1.7/admin-manual/installation-setup) chapter in the Admin Manual includes sub-directories for customization, installation, integrations, and upgrading. These sub-directories are not required, but can be helpful for organizing a chapter that covers many topics.

Chapters do not need to be linked to any toctrees or indexes.

### Pages

A page is an individual reST file, or reStructuredText file. reST files end with the extension `.rst`. All reST files should be nested within chapter directories, with the exception of the following:

* contents.rst - the top-level toctree for the documentation
* index.rst - the main index for the documentation, which acts as the homepage

All pages should begin with an anchor, which acts as the linking mechanism for the page. Below the anchor there should be a title, which is title-cased and enclosed top and bottom by equals signs. Note that the equals signs should match the length of the title. The title should be followed by introductory text about the page.

```
.. _my-great-page:

===================
My Great Page Title
===================

Introductory page text goes here.
```

#### Section headings

To break up longer pages, use section headings. Section headings in reStructuredText are a single line of text (no line breaks!) with an underline adornment. Similar to the title, the underline adornment should match the length of the title. Section headings should be sentence-case.

Section headings should be preceded by an anchor, which are used to link to the section from anywhere else in the documentation, including this page's table of contents. All first-level headings should be listed in the table of contents and therefore require an anchor. Lower-level headings only require a heading if you would like to include them in the table of contents or link to them from anywhere else in the documentation.

```
.. _my-great-page:

===================
My Great Page Title
===================

Introductory page text goes here.

.. _first-level:

This is a first-level section
-----------------------------

Information about this section.

A second-level section
^^^^^^^^^^^^^^^^^^^^^^

Detailed information about this subsection. Note that this section does not have
an anchor as we aren't going to link to it from anywhere else.

.. _another-first-level:

This is another first-level section
-----------------------------------

Detailed information about this subsection. Note that this section does not have
an anchor as we aren't going to link to it from anywhere else.

```

reStructuredText allows you to use any non-alpha-numeric character for the underline adornment; however, pages must be internally consistent. The Archivematica documentation has not been particularly consistent across pages with the characters used for adornment, but going forward we will try to use the following:

* Title: === (overlined AND underlined)
* First-level heading: ---
* Second-level heading: ^^^
* Third-level heading: +++
* Fourth-level heading level: ###

#### Table of contents

Include a table of contents after the page's introductory text block, linking to the anchor for each section. In reStructuredText, tables of contents are built by hand. The table of contents should be preceded by the italicized phrase _On this page_.

```
.. _my-great-page:

===================
My Great Page Title
===================

Introductory page text goes here.

*On this page*

* :ref:`This is a first-level section <first-level>`
* :ref:`This is another first-level section <another-first-level>`

.. _first-level:

This is a first-level section
-----------------------------

Information about this section.

A second-level section
^^^^^^^^^^^^^^^^^^^^^^

Detailed information about this subsection. Note that this section does not have
an anchor as we aren't going to link to it from anywhere else.

.. _another-first-level:

This is another first-level section
-----------------------------------

Information about this section. This section has an anchor since it's a
first-level section that will be reflected in the table of contents.

```

#### Text blocks

Text blocks should truncated after 80 characters.

```
Archivematica packages are hosted at packages.archivematica.org as a central
place to store packages for multiple operating systems. Packages for both Ubuntu
14.04 and 16.04 are available.
```

Code blocks are an exception to this rule. A line of code can extend beyond 80 characters since reStructuredText will not be able to parse a mid-line break.

```
   .. code:: bash

      sudo sh -c 'echo "ARCHIVEMATICA_DASHBOARD_DASHBOARD_SEARCH_ENABLED=false" >> /etc/default/archivematica-dashboard'
      sudo sh -c 'echo "ARCHIVEMATICA_MCPSERVER_MCPSERVER_SEARCH_ENABLED=false" >> /etc/default/archivematica-mcp-server'
      sudo sh -c 'echo "ARCHIVEMATICA_MCPCLIENT_MCPCLIENT_SEARCH_ENABLED=false" >> /etc/default/archivematica-mcp-client'
```

#### Back to the top

All pages should have a _Back to the top_ link at the bottom of the page, which refers to the page anchor.

```
:ref:`Back to the top <my-great-page>`
```

#### External Links

In the Archivematica documentation we are slowly converting all external links to use hyperlink targets, rather than embedded inline hyperlinks. This helps text blocks adhere to the 80-character limit.

Inline hyperlinks look like this:

```
Here is a link to a `reStructuredText Primer <http://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html`_
```

Instead, style hyperlinks as a target, like so:

```
Here is a link to the `reStructuredText Primer`_. You can also refer to
documentation about the `Sphynx documentation generator`_. 
```

At the very bottom of the page, create a list of external links. This list should be below the _Back to the top_ link. This list does not need to adhere to the 80-character limit.

```
.. _`reStructuredText Primer`: http://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html
.. _`Sphynx documentation generator`: http://www.sphinx-doc.org/en/master/index.html
```

#### Internal Links

To create a hyperlink to another section of the Archivematica documentation, use a [reference label](http://www.sphinx-doc.org/en/master/usage/restructuredtext/roles.html#ref-role) like this: 

```
:ref:`Processing configuration <dashboard-processing>`
````
In the example above, `dashboard-processing` is an anchor defined in another page from the same documentation repo. When linking to a page in another Archivematica documentation repo, precede the anchor with either `archivematica:` or `storageservice`. For example

```
:ref:`Administrators Manual <storageservice:administrators>` links to Storage Service documentation
:ref:`Appraisal <archivematica:appraisal>` links to Archivematica documentation
```

### Indexes

TODO

### Images

Images should be saved in an /images directory within the appropriate chapter. For example, in the [_transfer_](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual/transfer) chapter, there is an [images](https://github.com/artefactual/archivematica-docs/tree/1.7/user-manual/transfer/images) subdirectory that contains all images referenced in the pages in this chapter.

### Tables

Tables can be useful for organizing complex information. Add basic tables manually in the documentation with the `.. list-table::` directive or reference an externally created table. After creating a table in a program like Excel, save the table as a CSV file in a /csv directory within the appropriate chapter. Then reference the CSV file using the `.. csv-table::` directive in your reStructured Text file where you want to insert the table.

## 2. Audience

The Archivematica user community ranges from archivists and librarians to developers and systems administrators. These varied users all rely on the documentation to understand, implement, and maintain their Archivematica systems. Generally speaking, the User Manual applies to the former group while the Administrator Manual applies to the latter.

Assume that the audience has some background knowledge of digital preservation, software development, or software administration. The Archivematica documentation is not an introduction to digital preservation, so do not include general information about digital preservation theories or practices.

The Archivematica documentation is the place where users learn to use the software. Users are not looking for a narrative; they are looking for an answer. Write to answer the user's question, providing clear instructions for use of Archivematica.

## 3. Writing style

### Golden rules

Adapted from the [GNOME Documentation Style Guide V1.6, section 1.2](https://developer.gnome.org/gdp-style-guide/2.32/gdp-style-guide.html#fundamentals-2).

**Golden rule 1**
* Limit each sentence to less than 25 words.

**Golden rule 2**
* Limit each paragraph to one topic; limit each sentence to one idea; limit each procedure step to one action.

**Golden rule 3**
* Use explicit examples to demonstrate how the software works. Provide instructions rather than descriptions.

### Tone

* Write accessibly in clear, simple sentences intended for a global audience. Avoid colloquial language, humour, cultural references, and personal opinion. Keep your writing technical.
* Write from a second-person point of view. Use "you" and "your", not "my", "our", or "their".
* Avoid jargon and acronyms, if you can. Spell out acronyms at least once per page.
* Be consistent. Use the same consistently-formatted word or phrase for a concept throughout the documentation.
* Don't qualify or prejudge actions. Don't write that something is "easy" or "quick" as this is a deterrent if the user is not able to complete the action.
* Don't reference future development or features that don't yet exist.

### Formatting and punctuation

* Use sentence case for page titles and section headings.
* Use numbered lists for actions that happen in sequence.
* Use bulleted lists for most other lists.
* Truncate lines after 80 characters.
* Put UI elements in bold. If you're telling a user to click on the Start Transfer button, for example, the instruction should be "Click on **Start Transfer**."
* Use serial (Oxford) commas (preferred, not enforced).
* Use standard Canadian spelling and punctuation (preferred, not enforced).

### Images

[Images](http://docutils.sourceforge.net/docs/ref/rst/directives.html#images) in the Archivematica documentation usually take the form of screenshots.

* Avoid screenshots unless absolutely necessary.
* Always describe the content of the screenshot in the text of the documentation so that the content may be understood independently of the image. Do not rely on images as the only way to convey information.
* Provide an alt tag for all images.
* Use SVG or PNG images, rather than JPGs.
* Provide the highest resolution images possible.

### Admonitions

[Admonitions](http://docutils.sourceforge.net/docs/ref/rst/directives.html#admonitions) are specially-marked sections of text that impart important information to the user.

* Use red-flag admonitions (such as DANGER or WARNING) only when absolutely critical.
* Use gentler admonitions (such as IMPORTANT or NOTE) sparingly.
* Aim for no more than one admonition per section to reduce visual clutter.

### Local style

* MCPClient instead of MCP Client
* MCPServer instead of MCP Server
* Microservice instead of micro-service

## 4. Commit messages

Commits have two descriptive components: the summary and the message. The summary should be the first 50 characters. Because the summary is a title it should not have a full-stop at the end of its line. A blank line is then left between that and the message which will consist of lines of up to 72 characters. Here is a model of a commit message:

```
Capitalized, short (50 chars or less) summary

More detailed explanatory text, if necessary.  Wrap it to about 80
characters or so.  In some contexts, the first line is treated as the
subject of an email and the rest of the text as the body.  The blank
line separating the summary from the body is critical (unless you omit
the body entirely); tools like rebase can get confused if you run the
two together.

Further content comes after a blank line.
```

If a commit contains a small and obvious change, such as fixing a typo, you can include a summary only. Larger commits should include a full message that explains both the rationale and method for your changes. The commit message is your place to clarify your justification for a change, and will help both reviewers and future contributors understand why a change was made.

## Sources
This guide relied heavily upon work presented in the following resources:

* http://www.writethedocs.org/guide/writing/style-guides/
* https://developer.gnome.org/gdp-style-guide/2.32/gdp-style-guide.html