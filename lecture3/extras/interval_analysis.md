### Interval analysis example

(from Office Hours, December 7)

Nonterminating WHILE loop example:

```
    i = 0
                                i: [0, 0]
    WHILE (i >= 0):
                                i: [0, ∞]
        i := i + 1
                                i: [1, ∞]
```

Example of merging:

```
    if y = 3:
        x := 2              x: [2, 2]
    else:
        x := 4              x: [4, 4]

    // merge the two branches!
    x: [2, 4]
```
