The metadata specification in the header of the [[template files|Template Files]] helps to automatically generate a proof or definition page and makes submission properties machine-readable. It consists of the following five sections.

* Downloads: [Proof Template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/P/-temp-.md), [Definition Template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md)


# 1. Default properties that may not be changed

In the [proof template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/P/-temp-.md), these properties read as follows:

```yaml
layout: proof
mathjax: true
```

In the [definition template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md), these properties read as follows:

```yaml
layout: definition
mathjax: true
```

There is no need to change the values of these properties when writing a proof or definition.


# 2. Information about the submitter of the proof or definition

This section consists of the following properties:

```yaml
author: "Joram Soch"
affiliation: "BCCN Berlin"
e_mail: "joram.soch@bccn-berlin.de"
date: 2019-09-27 16:40:00
```

The field `date` is **required** and contains date and time in the [ISO date format](https://en.wikipedia.org/wiki/ISO_8601) `YYYY-MM-DD HH:MM:SS`. The field `author` is **required**, but you may use an alias, pseudonym or [GitHub](https://github.com/) username (see below), if you do not want to share your personal name. The fields `affiliation` and `e_mail` are **optional**, but sharing contact information is highly advisable for questions regarding your submission.


# 3. Hierarchy information locating a page in the [Table of Contents](https://statproofbook.github.io/I/Table_of_Contents)

This section includes taxonomical information, placing a submission in the currently accepted page hierarchy:

```yaml
title: "Template for The Book of Statistical Proofs"
chapter: "Name of the chapter"
section: "Name of the section"
topic: "Name of the topic"
theorem: "Name of the theorem"
```

In the [definition template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md), the last line reads as follows:

```yaml
definition: "Name of the definition"
```

For further information, please see:
* [Table of Contents](https://statproofbook.github.io/I/Table_of_Contents)
* [Wanted Theorems](https://docs.google.com/spreadsheets/d/1MIqVvAgcQL72HCPZ9KDaCZXZRVxBhkrEiLX1Dr7p4Kg/edit#gid=0)
* [[Naming Conventions]]


# 4. Sources used when writing down this proof or definition

This section includes bibliogaphical information, used to automatically generate references for providing sources of the submission:

```yaml
sources:
  - authors: "Author(s) of the source of the proof*"
    year: year when published*
    title: "Title of the source of the proof*"
    in: "Title of monography or name of journal**"
    pages: "volume, issue and/or page information** [* required, ** optional]"
    url: "https://optional.url/to-source/"
    doi: "optional.doi/of.source"
```

In the [definition template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md), the first three lines read as follows:

```yaml
sources:
  - authors: "Author(s) of the source of the definition*"
    year: year when published*
    title: "Title of the source of the definition*"
```

The fields `authors`, `year` and `title` are **required**. The fields `in`, `pages`, `url` and `doi` are **optional**.

For further information, please see:
* [[Citing Conventions]]


# 5. Metadata that is displayed at the bottom of a page

This section contains basic proof and definition information, being displayed at the bottom of each submission.

```yaml
proof_id: "P0"
shortcut: "-temp-"
username: "StatProofBook"
```

In the [definition template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md), the first line reads as follows:

```yaml
def_id: "D0"
```

Together with the date and time information from above, the information is provided [e.g. as follows](https://statproofbook.github.io/P/mvn-ltt):

> **Metadata:** ID: P1 \| shortcut: mvn-ltt \| author: [JoramSoch](https://github.com/JoramSoch) \| date: 2019-08-27, 12:14.

Before entering `proof_id` and `definition_id`, you should check the chronological lists [Proof by Number](https://statproofbook.github.io/I/Proof_by_Number) and [Definition by Number](https://statproofbook.github.io/I/Definition_by_Number), usually containing all the proofs and definitions added to the archive so far. When entering `shortcut`, you should adhere to our [[naming conventions|Naming Conventions]].

When you enter your [GitHub username](https://www.wikidata.org/wiki/Property:P2037) into `username`, the metadata information at the bottom of the proof or definition [will link to your GitHub profile](https://statproofbook.github.io/credits/). If you do not fill the `username` field, the value of the field `author` (see above) will be used without hyperlink. If you also haven't filled the `author` field (although it's required), then the page author will be given as "unknown".

For further information, please see:
* [Contributor Credits](https://statproofbook.github.io/credits/)
* [[Naming Conventions]]