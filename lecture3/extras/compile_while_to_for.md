# Compiling WHILE to FOR?

Related to the poll on 11/4

compiling WHILE loop to FOR loop?

In some languages, it would be possible.
Thanks to a student for pointing this out. For example, in C for loops have a condition
built in, so we could compile for instance:

```
while (cond) {
    BODY
}
```

to:

```
for (; cond; ;) {
    BODY
}
```

For the poll, I had in mind something more like Python, or FORLOOP for the homework.
For these examples, it's not possible to compile a while loop to a for loop.

```
for i in range(10):

FORLOOP language:

for x from 1 to 10:
```

If I ask about this, I will be more clear to describe what type of for loop I have in mind.

Keep in mind that syntactic sugar always goes from higher level of abstraction, to lower.
So even in C, this wouldn't be a very natural example.
(in order of higher to lower level of abstraction: we could compile FOR loops to WHILE loops, then to
 loop/break statements, then to plain jump instructions or label/goto.)

Here is the other example of compiling WHILE to loop with break:

```
while (cond) {
    BODY
}
```

to:
```
loop {
    if !cond {
        break;
    }
    BODY;
}
```
