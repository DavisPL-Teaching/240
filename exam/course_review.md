# ECS 240 Course Review and Final Study Guide

(*) Means it is especially important.

(-) Means you need to know the definition only, and not about the concept in detail.

### Lecture 1: Foundations

- Definition of a programming language (*)

- Syntax

    Definition, view as a set of valid programs

    Recursive grammars; correspondence with enums

    Philosophy: why restrict syntax?

    Formal grammars, ambiguous grammars

- Semantics

    (INPUT, prog, OUTPUT) definition -- view as an oracle or set (*)

    How to apply it to real examples

    Ambiguous semantics (informal)

    Nondeterministic semantics

    Ways to give a semantics, reference interpreters

    Ways to state semantics more formally:
        operational -- know rough idea of how this works
        denotational (-)
        axiomatic (-)

- Nondeterministic semantics (*)

    Definition, why it is useful

    Different reasons for nondeterminism - distinction between
        + inherent nondeterminism (like randomness)
        + under-defined behavior to enable compiler optimizations
        + under-defined behavior to allow future changes to the language

    UB - definition, uses, why important (*)

- Backwards compatibility

    Semantic containment! (We didn't look at syntactic extensions)
    S2 ⊆ S1

    Program refinement

- Interpreters

    Definition of interpreter satisfying a semantics (*)

    Def of interpreter

    Definition of a reference interpreter (*)

- Definition of a lexer and parser (-)

- From the HW

    + Be able to work with an example language and its semantics

    + Definition of a simulation function f

- Some Rust philosophy/properties

    + Explicit is better than implicit

    + Restrict the syntax to prevent bugs at compile time --
        memory safety errors, etc.

    + Memory safety, no UB.

### Lecture 2: Compilers and Optimization

- What is a compiler?

      Compiler vs. interpreter

      Relation and differences

      Definition of compiler correctness (from the HW 1a)
      (M, S, and T)

      Be able to apply these definitions to an example
      language or simple example program
      (see: HW)

- Compiler concepts

    + Motivation: why IRs? (*)

    + Examples of how languages can differ in important ways:
      variable mutability, local vs. global scope, availability
      of different types (int vs. bool), fixed-width versus
      unbounded integers

    + Syntactic Sugar and its use/meaning (*)

    + Platform-specific code and its use/meaning (*)

    + Perform optimizations/analysis at the mid-level IR level

    + Compiler passes

- Optimizations

    + When is an optimization valid?

        Why an optimization can be valid in one context and another

    + Important example optimizations:

        Constant propagation

        Dead code elimination

    + Able to apply these concepts on an example program

- Control-flow graph (*)

    + Definition, use case

    + How it relates to static analysis

- WHILE language

    + Main features needed for a general Turing-complete language:

        Variables and Assignment
        Type that can store infinite data (e.g., unbounded integer)
        Sequencing
        Branching
        Loops

- Optimization relation to static analysis.

### Lecture 3: Static Analysis

- Definition (*)

    Difference from dynamic analysis

    Motivation

    General form of a static analysis pass / problem (*)

    Examples:

        Interval analysis
        Dead code detection

- Soundness and Completeness

    Requires a "set" of output

    Motivation for why this definition

    Examples for interval analysis, dead code detection, constant propagation

- Undecidability and Turing completeness

    + Def of Turing completeness

    + Def of "Decidable"

    + Rice's theorem (informal) (*)

    + Compiler full employment theorem

- Interval analysis

    Def of the problem

    Calculation for expressions and programs; loop-until-fixpoint

    Termination: clamping, why it works

    Ability to apply to an example program

- Abstract form required:

    What we need:
    - merge function: a way of combining the two sets of intervals at different program points
    - clamp function: allowed the whole thing to terminate

    - Relation to abstract interpretation. (-)
