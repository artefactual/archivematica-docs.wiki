The Archivematica project uses the [Sphinx Documentation Generator](http://www.sphinx-doc.org/en/stable/) as the basis for the Archivematica manuals. Sphinx is an open-source documentation generator that uses reStructuredText (reST) markup format as its basis, and converts reST files into HTML, PDF, and EPub formats. It enforces indexes and versioning, two things that help keep the documentation streamlined and well-organized.

[reStructuredText](http://docutils.sourceforge.net/rst.html) (reST) is a lightweight markup language used in Sphinx documentation, which is human-readable in either raw (e.g. the text file itself) or processed (e.g. HTML document) form.

If you wish to edit the Archivematica documentation, you must first install Sphinx and clone the documentation repository on your local computer:

1. Install pip: `sudo apt-get install python-pip`.
2. Install Sphinx: `sudo pip install -U Sphinx`.
3. Locate the clone link by going to the main page of the repository, clicking on **Clone or download**, and copying the URL. In this case, the URL is `git@github.com:artefactual/archivematica-docs.git`.
4. Clone the documentation repository: `git clone git@github.com:artefactual/archivematica-docs.git`.
5. Run `git pull --rebase` to make sure you’re up to date.