When [submitting a proof or definition]((https://statproofbook.github.io/contribute/)) to "The Book of Statistical Proof" via GitHub, you can optionally also update the index pages of the archive – which consists of two steps.

# Step 1: Edit [ToC.md](https://github.com/StatProofBook/StatProofBook.github.io/blob/master/I/ToC.md)

When you have added a proof or definition to your local repository, you may use the sectioning information entered into [[lines 10-14 of the metadata fields|Metadata-Fields#3-hierarchy-information-locating-a-page-in-the-table-of-contents]] to locate your submission within the [Table of Contents](https://statproofbook.github.io/I/ToC) (ToC).

To this end, navigate to the respective position in `ToC.md` and type

```markdown
X.Y.Z. **[Name of the theorem](/P/[shortcut])** <br>
```

for entering a proof or

```markdown
X.Y.Z. *[Name of the definition](/D/[shortcut])* <br>
```

for entering a definition

* where X, Y and Z are the [[section, topic and theorem/definition indices|Metadata-Fields#3-hierarchy-information-locating-a-page-in-the-table-of-contents]].


# Step 2: Run [update.py](https://github.com/StatProofBook/StatProofBook.github.io/blob/master/update.py)

When you have added a proof or definition to your local repository and added this submission to the [Table of Contents](https://statproofbook.github.io/I/ToC), you can additionally run the [Python script](https://en.wikipedia.org/wiki/Python_(programming_language)) `update.py`. Essentially, this program will do two things:

1. It will check whether all proof files in the `/P/` sub-directory and all definition files in the `/D/` sub-directory are **manually** referenced in `ToC.md`. If this is not the case, it will throw a warning for each file that is not contained.

2. It will write all valid proof and definition files into **automatically** generated index pages:

   * [Proof by Number](https://statproofbook.github.io/I/PbN)
   * [Proof by Topic](https://statproofbook.github.io/I/PbT)
   * [Proof by Author](https://statproofbook.github.io/I/PbA)
   * [Proofs without Source](https://statproofbook.github.io/I/PwS)
   * [Definition by Number](https://statproofbook.github.io/I/DbN)
   * [Definition by Topic](https://statproofbook.github.io/I/DbT)
   * [Definition by Author](https://statproofbook.github.io/I/DbA)
   * [Definitions without Source](https://statproofbook.github.io/I/DwS)

You should see command-window output similar to the following:

```
-> StatProofBook Index Generator:
   - 156 files found in proof directory!
   - 92 files found in definition directory!
1. Table of Contents:
   - 156 proofs found in table of contents!
   - 92 definitions found in table of contents!

2a.Proof by Number:
   - successfully written to disk!
2b.Definition by Number:
   - successfully written to disk!

3a.Proof by Topic:
   - successfully written to disk!
3b.Definition by Topic:
   - successfully written to disk!

4a.Proof by Author:
   - successfully written to disk!
4b.Definition by Author:
   - successfully written to disk!

5a.Proofs without Source:
   - successfully written to disk!
5b.Definitions without Source:
   - successfully written to disk!
```

Once you commit all your changes, these index files will also be updated on the webpage!


# Note: Don't worry ...

... if you don't perform both of these steps or any of them. If you choose not to edit the table of contents (Step 1) or run the index page generator (Step 2), this will be taken care of when your submission is merged into the master branch by the administrator ([StatProofBook](https://github.com/StatProofBook) or [JoramSoch](https://github.com/JoramSoch)).