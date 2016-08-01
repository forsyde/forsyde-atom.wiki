This page is a working log for the experiments done during the quest for understanding and describing untimed MoCs as part of the atom framework.


## Premise

Timed MoCs are naturally described by atoms due to their inherent structured computation on events. There is a one-to-one mapping of functions to signals, in a "zipped list" manner. Considering the simplified model where we annotate `S a` as the signal having the value type of `a`, then the process (synch layer) which synchronizes three signals

    S a -> S b -> S c -> S d        -- (1)

can be easily mirrored by the lower level (behavior layer) function with three arguments

    a -> b -> c -> d                -- (2)

Untimed MoCs are a different kind of monster. The one-to-one projection (if we consider function graphs) across layers is broken due to the fact that we introduce the concepts of "production and consumption rates". Using this terminology, one could translate function `(2)` into: _the function which takes exactly **one** token from `S a`, **one** token from `S b` and **one** token from `S c` and produces **one** token for `S d`_. As one can imagine, this is not the case any more, since there can be different numbers of consumed/produced tokens, which can vary depending on the MoC subclass.

## Practical representations

Most frameworks describing untimed MoCs, including ForSyDe, represent functions with different rates as functions on (buffer) arrays, vectors or lists. Thus a function which operates on the process `(1)` might be represented as 

    [a] -> [b] -> [c] -> [d]

Now comes the big challenge: how to express the actual production and consumption rates (i.e. natural numbers) in the atom framework? The problem poses great difficulties since atoms are designed as _binary_ operators, having functions on one side and signals on the other.

### Alternative 1

The first attempt of implementing SDF atoms tupled consumption rates next to each signal. For example, the `-$-` atom operator is defined as:

    (-$-) :: ([a] -> b) -> (Int, S a) -> S b

Following the examples set by the timed atoms, to form an atom pattern for a 3-input `comb` one would write

    comb3 f (c1, c2, c3) p s1 s2 s3 
      = cat p $ (f :: [a] -> [b] -> [c]) -$- (c1, s1) -*- (c2, s2) -*- (c3, s3)

As you can see, we _need_ to introduce a `cat` atom operator having the signature `cat :: Int -> S [d] -> S d` which both checks if the production rate is respected and concatenates all the lists into a stream of tokens.

|      |      |
| ---- | ---- |
| Pros | * flexible & simple to implement |
|      | * the format could express other MoCs as well (e.g. CSDF) | 
| Cons | * needs the `cat` "atom" which is really a utility (has no synch/applicative semantic) |
|      | * cannot create patterns more complex than `comb` due to the fact that each intermediate signal _must_ be tupled with a parameter (rate) and checked at the output |

Conclusion: this format implies too many "practical workarounds" which do not only distance the framework from the formalism proposed, but would make everything ugly and unmanageable. 

