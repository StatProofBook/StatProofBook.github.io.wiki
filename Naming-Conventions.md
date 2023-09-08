When adding a proof or definition to "The Book of Statistical Proofs", please try to adhere to the following rules for title and shortcut of your submission.


# Naming Proofs

1. The **title of a proof** typically combines the [[name of the theorem|Metadata Fields]] with the [[topic it belongs to|Metadata Fields]].

   * Example: "[Linear transformation theorem for the multivariate normal distribution](https://statproofbook.github.io/P/mvn-ltt)", a page on the linear transformation theorem (theorem) applied to the multivatiate normal distribution (topic).

   There are exceptions to this.

   * Example: "[Bayes’ theorem](https://statproofbook.github.io/P/bayes-th)" and "[Bayes’ rule](https://statproofbook.github.io/P/bayes-rule)", pages on Bayes’ theorem and rule (theorems), currently filed under Bayesian inference (topic).

2. The **shortcut of a proof** typically connects abbreviations of the topic and of the theorem.
 
   * Example: `mvn` (for "multivariate normal distribution") + `ltt` (for "linear transformation theorem) = `mvn-ltt` (for "[Linear transformation theorem for the multivariate normal distribution](https://statproofbook.github.io/P/mvn-ltt)").

   There are exceptions to this.

   * Example: `bayes-th` (for "[Bayes’ theorem](https://statproofbook.github.io/P/bayes-th)") and `bayes-rule` (for "[Bayes’ rule](https://statproofbook.github.io/P/bayes-rule)").


# Naming Definitions

1. The **title of a definition** is typically the name of the [[mathematical object|Metadata Fields]] it describes.

   * Example: "[Multivariate normal distribution](https://statproofbook.github.io/D/mvn)", a page on the multivatiate normal distribution (definition).

   When the title of a definition is identical to the name of the topic it belongs to, the value of the [[metadata field|Metadata Fields]] "definition" may be set to "Definition".

   * Example: `definition: "Definition"`, in "[Multivariate normal distribution](https://statproofbook.github.io/D/mvn)".

2. The **shortcut of a definition** is typically the most straightforward abbreviation of the defined object, generally without hyphens.
 
   * Example: `mvn` (for "[Multivariate normal distribution](https://statproofbook.github.io/D/mvn)").

   There are exceptions to this, especially when there are there is a concept which allows for the definition of sub-concepts.

   * Example: `ent-cond` (for "[Conditional entropy](https://statproofbook.github.io/D/ent-cond)").


# Table of Contents

For filling in [[metadata fields|Metadata Fields]] containing **hierarchy information**, locating a proof or definition in the currently accepted page hierarchy, please consult the [Table of Contents](https://statproofbook.github.io/I/ToC).

* Example: "[Maximum likelihood estimation for the general linear model](https://statproofbook.github.io/P/glm-mle)" (Proof)

```yaml
title: "Maximum likelihood estimation for the general linear model"
chapter: "Statistical Models"
section: "Multivariate normal data"
topic: "General linear model"
theorem: "Maximum likelihood estimation"
```

* Example: "[Joint cumulative distribution function](https://statproofbook.github.io/D/cdf-joint)" (Definition)

```yaml
title: "Joint cumulative distribution function"
chapter: "General Theorems"
section: "Probability theory"
topic: "Cumulative distribution function"
definition: "Joint cumulative distribution function"
```