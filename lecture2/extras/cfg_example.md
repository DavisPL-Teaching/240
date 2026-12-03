# CFG example

Here is a simple WHILE program:

```
1. x := 3
2. y := 5
3. while (x < 10)
4.     x := x + 1
5.     y := y + x
end.
```

CFG:
    2 different ways:
    1) 1 node per line of source node
    2) 1 node per basic block (BB)

For the first approach (1):
We would end up with something like this:

```
                        ----------
                        |        |
                        v        |
(1) -> (2) -> (3) -> (4)   -> (5)
                |               |
                |               v
                -------------> (end)
```

(Note: this assumes, at the end of the while loop, we jump to the start.
    This is also the assumption that was used on HW2, for BF.)

similar BF program: `++[++]`

For the second approach (2):

def of basic block:
        sequence of instructions that is always executed in order, we only
        jump away at the end of the instructions, and we never jump
        into the middle of the sequence.

we would end up with something like the following:

```
            -----
            v   |
(BB1-3) -> (BB4-5) -> (end)
        |                  ^
        -------------------|
```
