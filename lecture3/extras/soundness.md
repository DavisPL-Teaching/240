### Examples of Soundness

(from Office Hours, December 7)

Note that, soundness/completeness flips when you swap the set of values returned with its negation.
This is particularly important for dead code elim, for example
(we want it to be sound on the set of points that *is* reached, not on the set of points that is not reached.)

Interval analysis: returns an interval [a, b] for each var/line in program
    Want it to be sound: [a, b] should overapproximate real set of program behaviors

Dead code elimination: returns a set of program points that are reached (reached on some execution) - i.e., NOT dead
    Want it to be sound: set of program points that are reached is an overapproximation of the real set fo program behaviors

Constant propagation: returns for each program point, the set of variables that are NOT constant at that program point
