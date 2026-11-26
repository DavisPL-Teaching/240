# ECS 240 Course Review and Final Study Guide

### Lecture 1: Foundations

(-) Means you need to know the definition only,
and not about it in much detail.

(*) Means it is especially important.

- Definition of a programming language (*)

- Syntax = set of valid programs

    Recursive grammars; correspondence with enums

    Philosophy: why restrict syntax?
    Preventing programmer errors

    Formal grammars, ambiguous grammars

- Semantics = set of valid behaviors (for those programs)

    (INPUT, prog, OUTPUT) definition (*)

    How to apply it to real examples

    Ambiguous semantics (informal)

    Nondeterministic semantics

    Ways to state semantics more formally:
        operational -- know rough idea of how this works
        denotational (-)
        axiomatic (-)

- Nondeterministic semantics (*)

    Definition, why it is useful

    Different reasons for nondeterminism - inherent nondeterminism
    (like randomness), under-defined behavior to enable compiler
    optimizations

    UB - definition, uses, why important (*)

- Backwards compatibility

    Semantic containment! (We didn't look at syntactic extensions)
    S2 ⊆ S1

    Also: program refinement

- Interpreters

    Definition of interpreter satisfying a semantics (*)

    Definition of a reference interpreter (*)

    How to define semantics from a reference interpreter

- Definition of a lexer and parser (-)

- From the HW

    + Be able to work with an example language and its semantics

    + Definition of a simulation function f

- Rust: some philosophy

    + Explicit is better than implicit

    + Restrict the syntax to prevent bugs at compile time --
        memory safety errors, etc.

    + Memory safety, no UB.

### Lecture 2: Compilers and Optimization

- What is a compiler?

      Compiler vs. interpreter

      Relation between the two,
      important differences

      Definition of compiler correctness (from the HW 1a)
      (M, S, and T)

      Be able to apply these definitions to an example
      language or simple example program
      (see: HW)

- Compiler concepts

    + Motivation: why IRs? (*)

    + Examples of how languages can differ in important ways: e.g.
      variable mutability, local vs. global scope, availability
      of different types (int vs. bool), fixed-width versus
      unbounded integers

    + Syntactic Sugar (*)

    + Platform-specific code (*)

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

- General form of a static analysis pass / problem (*)

    Examples:
        Interval analysis
        Dead code detection

- Soundness and Completeness

    Requires a "set" of output

    Motivation for why this definition

- Undecidability and Turing completeness

    + Rice's theorem (informal) (*)

    + Compiler full employment theorem (-)

- Interval analysis

    Loop-until-fixpoint example for interval analysis

    Finiteness and termination, why it matters

    Ability to apply to an example program

- Abstract form required:

    What we need:
    - merge function: a way of combining the two sets of intervals at different program points
    - clamp function: allowed the whole thing to terminate

    - Relation to abstract interpretation. (-)
