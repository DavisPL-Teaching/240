### Examples: Program Equivalence and Program Refinement

(from Office Hours, December 7)

    Example:
    Program equivalence: replace
        x += 1
    with:
        x := x + 1


    Program refinement (RandProg):
        FlipCoin(x)

    with
        x := True

    Equivalent programs are also refinements, but not necessarily
    vice versa.

    Another example:
    replace
        P1 =
        x += 1;
        x += 1;
    with:
        P2 =
        x += 2;

    This is program equivalence.
    P1 and P2 are equivalent
    P1 is a refinement of P2 (P1 subset of P2)
    P2 is a refinement of P1 (P2 subset of P1)
