# What is a merge function in static analysis?

```
if y > 5 {
    x = 5
    // what is interval for x?
    // x: [5, 5]
} else {
    x = 10
    // x: [10, 10]
}
// combine two branches!
// interval for x here?
// x: [5, 10]
// ^^^ computation of x above (combining the two branches) is the merge function.
// In this case, the merge function just takes the union of the two intervals.
```
