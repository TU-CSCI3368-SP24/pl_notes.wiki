Operational semantics is how we can give meaning to programming languages in a formal, mathematical way.
Here's how we read Semantics using an example from the British v2.1 specs:

$$ NUM \frac{}{\sigma \vdash n \Downarrow n} $$

NUM is our label for the rule being described.

$\sigma$ represents the state of the computation before and after the evaluation.

$\vdash$, the logical deduction symbol, just kind of separates our context on the left from our conclusions on the right.

$\Downarrow$: This arrow symbol means "reduces to".

n is our numeric value that we're evaluating. The one on the left is the before, the one on the right is our result.

Because any number just evaluates to itself, this expression basically just says, for a number n in state $\sigma$, n reduces to itself. AKA, a number in our language is just a number.
