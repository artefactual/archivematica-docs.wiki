## 1. Audience

The Archivematica user community ranges from archivists and librarians to developers and systems administrators. These varied users all rely on the documentation to understand, implement, and maintain their Archivematica systems. Generally speaking, the User Manual applies to the former group while the Administrator Manual applies to the latter.

Assume that the audience has some background knowledge of digital preservation, software development, or software administration. The Archivematica documentation is not an introduction to digital preservation, so do not include general information about digital preservation theories or practices.

The Archivematica documentation is the place where users learn to use the software. Users are not looking for a narrative; they are looking for an answer. Write to answer the user's question, providing clear instructions for use of Archivematica.

## 2. Structure

### Manuals

### Pages

### Sections

## 3. Style

### Golden rules

From the [GNOME Documentation Style Guide V1.6, section 1.2](https://developer.gnome.org/gdp-style-guide/2.32/gdp-style-guide.html#fundamentals-2).

**Golden rule 1**
* Limit each sentence to less than 25 words.
* Limit each procedure step to 23 words.

**Golden rule 2**
* Limit each paragraph to one topic.
* Limit each sentence to one idea.
* Limit each procedure step to one action.

**Golden rule 3**
* Use explicit examples to demonstrate how the software works. Provide instructions rather than descriptions.

**Golden rule 4**
* Write in a neutral tone. Avoid colloquial language, humour, cultural references, and personal opinion. Keep your writing technical.

### Tone and content

The Archivematica documentation is a technical manual and should be written with an informal but technical tone. Be particularly mindful of the following things:

* Write accessibly in clear, simple sentences intended for a global audience.
* Avoid jargon and acronyms. The Archivematica documentation does not include a glossary, so be extra mindful about defining domain-specific terminology.
* Be consistent. Use the same word or phrase for a concept throughout the documentation.
* Don't qualify or prejudge actions. Don't write that something is "easy" or "quick" as this is a deterrent if the user is not able to complete the action.
* Don't reference future development or features that don't yet exist.

### Formatting, punctuation, and organization

* Use sentence case for page titles and section headings.
* Use numbered lists for actions that happen in sequence.
* Use bulleted lists for most other lists.
* Truncate lines after 80 characters.
* Put UI elements in bold.

Preferred, but not required:
* Use serial (Oxford) commas.
* Use standard Canadian spelling and punctuation.

### Images
* Avoid screenshots unless absolutely necessary.
* Always describe the content of the screenshot so that the content may be understood independently of the image.
* Provide an alt tag for all images.
* Use SVG or PNG images, rather than JPGs.
* Provide the highest resolution images possible.

## 3. Commit messages

Commits have two descriptive components: the summary and the message. The summary is the first 72 characters, while anything beyond 72 characters will be in the message. Here is a model of a commit message:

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

## 4. 

## Resource list

This guide relied heavily upon work presented in the following resources:

* http://www.writethedocs.org/guide/writing/style-guides/
* https://developer.gnome.org/gdp-style-guide/2.32/gdp-style-guide.html