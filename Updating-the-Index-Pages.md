When [submitting a proof or definition]((https://statproofbook.github.io/contribute/)) to "The Book of Statistical Proof" via GitHub, you can optionally also update the index pages of the archive – which consists of two steps.

# Step 1: Edit [Table_of_Contents.md](https://github.com/StatProofBook/StatProofBook.github.io/blob/master/I/Table_of_Contents.md)

When you have added a proof or definition to your local repository, you may use the sectioning information entered into [[lines 10-14 of the metadata fields|Metadata Fields]] to locate your submission within the [Table of Contents](https://statproofbook.github.io/I/Table_of_Contents).

To this end, navigate to the respective position in `Table_of_Contents.md` and type

```markdown
X.Y.Z. **[Name of the theorem](/P/[shortcut])** <br>
```

for entering a proof or

```markdown
X.Y.Z. *[Name of the definition](/D/[shortcut])* <br>
```

for entering a definition

* where X, Y and Z are the [[section, topic and theorem/definition indices|Metadata Fields]].


# Step 2: Run [update.py](https://github.com/StatProofBook/StatProofBook.github.io/blob/master/update.py)

When you have added a proof or definition to your local repository and added this submission to the [Table of Contents](https://statproofbook.github.io/I/Table_of_Contents), you can additionally run the [Python script](https://en.wikipedia.org/wiki/Python_(programming_language)) `update.py`. Essentially, this program will do two things:

1. It will check whether all proof files in the `/P/` sub-directory and all definition files in the `/D/` sub-directory are **manually** referenced in `Table_of_Contents.md`. If this is not the case, it will throw a warning for each file that is not contained.

2. It will write all valid proof and definition files into **automatically** generated index pages:

   * [Proof by Number](https://statproofbook.github.io/I/Proof_by_Number)
   * [Proof by Topic](https://statproofbook.github.io/I/Proof_by_Topic)
   * [Proof by Author](https://statproofbook.github.io/I/Proof_by_Author)
   * [Proofs without Source](https://statproofbook.github.io/I/Proofs_without_Source)
   * [Definition by Number](https://statproofbook.github.io/I/Definition_by_Number)
   * [Definition by Topic](https://statproofbook.github.io/I/Definition_by_Topic)
   * [Definition by Author](https://statproofbook.github.io/I/Definition_by_Author)
   * [Definitions without Source](https://statproofbook.github.io/I/Definitions_without_Source)

Once you commit all your changes, these index files will also be updated on the webpage!


# Note: Don't worry...

...if you don't perform both of these steps or any of them. If you choose not to edit the table of contents (Step 1) or run the index page generator (Step 2), this will be taken care of when your submission is merged into the master branch by the administrator.