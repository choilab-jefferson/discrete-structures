# discrete-structures

## Discrete Structures with Python

Logic, proofs, sets, number theory, induction, recursion, regex, relations, FSMs, and combinatorics.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/discrete-structures/#lecture-notes](https://qradiomics.com/courses/discrete-structures/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 281 (Spring 2020, Spring 2021)*


### Module 1 — Foundations

| Chapter | What you learn |
|---|---|
| [Python Basics](Chapter01_Python_Basics.ipynb) | Types, comprehensions, dicts, even Fibonacci |
| [Logic & Proofs](Chapter02_Logic_and_Proofs.ipynb) | Truth tables, De Morgan, inference rules, quantifiers, `sympy` |
| [Set Theory](Chapter03_Set_Theory.ipynb) | Union, intersection, difference, complement, power set |

### Module 2 — Number Theory & Counting

| Chapter | What you learn |
|---|---|
| [Number Theory & Modular Arithmetic](Chapter04_Number_Theory.ipynb) | Euclidean GCD, Bézout, Sieve of Eratosthenes, tiny RSA |
| [Combinatorics & Probability](Chapter09_Combinatorics_and_Probability.ipynb) | Permutations, combinations, Inclusion–Exclusion, Birthday Paradox |

### Module 3 — Induction & Recursion

| Chapter | What you learn |
|---|---|
| [Induction & Recursion](Chapter05_Induction_and_Recursion.ipynb) | Weak/strong induction, Hanoi, binary tree structural induction |

### Module 4 — Formal Languages, Relations & Automata

| Chapter | What you learn |
|---|---|
| [Regular Expressions](Chapter06_Regular_Expressions.ipynb) | Character classes, digits/words, quantifiers with `re` |
| [Relations & Directed Graphs](Chapter07_Relations_and_Directed_Graphs.ipynb) | Reflexive/symmetric/transitive checks, Warshall closure |
| [Finite State Machines (DFA)](Chapter08_Finite_State_Machines.ipynb) | Formal 5-tuple, 4-state parity DFA, custom runner |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Python Basics | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter01_Python_Basics.ipynb) |
| Module 1: Logic & Proofs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter02_Logic_and_Proofs.ipynb) |
| Module 1: Set Theory | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter03_Set_Theory.ipynb) |
| Module 2: Number Theory & Modular Arithmetic | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter04_Number_Theory.ipynb) |
| Module 2: Combinatorics & Probability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter09_Combinatorics_and_Probability.ipynb) |
| Module 3: Induction & Recursion | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter05_Induction_and_Recursion.ipynb) |
| Module 4: Regular Expressions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter06_Regular_Expressions.ipynb) |
| Module 4: Relations & Directed Graphs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter07_Relations_and_Directed_Graphs.ipynb) |
| Module 4: Finite State Machines (DFA) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/discrete-structures/blob/main/Chapter08_Finite_State_Machines.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/discrete-structures.git
cd discrete-structures
pip install -r requirements.txt
jupyter lab
```
