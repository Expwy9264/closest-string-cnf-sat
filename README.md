# Exponent savings for fixed-alphabet Closest String transfer to unrestricted CNF-SAT

**Yue Wang**  
Sichuan University, Chengdu, China  
[ORCID](https://orcid.org/0009-0003-9619-2827)

**Preprint · 2026**

[Read the paper (PDF)](Manuscript.pdf) | [Download verification materials](Online-Resources.zip)

---

## Overview

Can Closest String over a fixed alphabet of size greater than
two beat exhaustive search by a fixed fraction of the length
exponent?

Abboud and coauthors posed this question in Open Question 7
at the 2023 European Symposium on Algorithms (ESA).

This paper proves that a fixed exponent saving for Closest
String over even one fixed alphabet of size greater than two
would yield a fixed exponent saving for unrestricted CNF-SAT.

The reduction accommodates explicit complete input strings,
unrestricted centers, and arbitrary fixed polynomial dependence
on the target input size.

## Main contributions

### 1. An exponent-preserving reduction

A deterministic fine-grained reduction from arbitrary-width
CNF-SAT to fixed-alphabet Closest String, with explicit control
of the search dimension, output size, number of instances,
and total construction time.

### 2. A metric-independent encoding technique

A reduction from logarithmic-arity Boolean predicates to
clauses of positive symbol equalities on distinct positions,
with arbitrarily small relative storage redundancy.

The construction can be studied independently of its
application to Hamming distance.

### 3. Simultaneous recovery from packed arrays

A high-rate encoding that supports the recovery of several
distinct bits from a single packed array through disjoint
sets of auxiliary arrays.

### 4. Classical and quantum implications

The exponent transfer applies to deterministic and
bounded-error randomized algorithms, with a corresponding
transfer between square-root search bounds for quantum
algorithms.

The algorithmic implications are unconditional. The
associated conditional lower bounds depend on satisfiability
hypotheses in the corresponding computational models.

## Related open question

Amir Abboud et al., ESA 2023, Open Question 7.

[Original paper on Dagstuhl Research Online Publication Server](https://drops.dagstuhl.de/storage/00lipics/lipics-vol274-esa2023/LIPIcs.ESA.2023.3/LIPIcs.ESA.2023.3.pdf)

## Repository contents

| File | Description |
| --- | --- |
| [Manuscript.pdf](Manuscript.pdf) | Complete 32-page manuscript, including proofs and appendices |
| [Online-Resources.zip](Online-Resources.zip) | Verification software, certificates, reference outputs, and reproduction instructions |

## Computational verification

The supplementary materials include:

- Six deterministic finite computational checks.
- A graph certificate and independent verification routines.
- Reference outputs and SHA-256 integrity checks.
- A separate exhaustive check of the common-background
  construction over all 19,683 ternary centers of length nine.

The computational checks examine finite instances of the
constructions. The general mathematical results are established
by the proofs in the manuscript.

### Requirements

- Python 3.9 or later
- Python standard library only

### Reproduction

Extract `Online-Resources.zip` and consult `README.txt`.

Extract the enclosed `closest-string-software.zip` and run
the following commands from its extracted directory:

    python reproduce.py
    python test_reproduce.py

The independent common-background check can be run from
the outer extracted directory:

    python common_background.py

Run these commands without Python optimization flags.

## Research transparency

The author directed the investigation, established the
quantitative requirements of the reduction, and personally
verified the principal mathematical arguments and
computational results.

The manuscript provides a detailed disclosure of the use
of OpenAI Codex in mathematical development, computational
verification, literature research, and manuscript preparation.

The author takes responsibility for all content.

## Citation

Yue Wang. *Exponent savings for fixed-alphabet Closest String
transfer to unrestricted CNF-SAT*. Preprint, 2026.

## Keywords

Fine-grained complexity, Closest String, CNF-SAT, Hamming
distance, batch codes, conditional lower bounds.
