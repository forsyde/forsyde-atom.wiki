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

    comb3 (c1, c2, c3) p f s1 s2 s3 
      = cat p $ f -$- (c1, s1) -*- (c2, s2) -*- (c3, s3)
      :: (Int, Int, Int) -> Int -> ([a] -> [b] -> [c]) -> S a -> S b -> S c

As you can see, we _need_ to introduce a `cat` atom operator having the signature `cat :: Int -> S [d] -> S d` which both checks if the production rate is respected and concatenates all the lists into a stream of tokens.

|      |      |
| ---- | ---- |
| Pros | * flexible & simple to implement |
|      | * the format could express other MoCs as well (e.g. CSDF) | 
| Cons | * needs the `cat` "atom" which is really a utility (has no synch/applicative semantic) |
|      | * cannot create patterns more complex than `comb` due to the fact that each intermediate signal _must_ be tupled with a parameter (rate) and checked at the output |

Conclusion: this format implies too many "practical workarounds" which do not only distance the framework from the formalism proposed, but would make everything ugly and unmanageable. 

### Alternative 2

This format adds a feature to the previous description which diminishes the need for a "post-action" atom. But before we introduce it, I would like to try to understand _what_ a vector/list is, and _why_ we use such a container to express function arguments. 

The definition of untimed MoCs in a tagged signal model specifies that the order of the tags is partial, this means that `exists t1, t2 . t1 <= t2 || t2 <= t1`. So basically we use a list of tokens (since the tags are implicit) to specify which tokens have the same tag. This can easily be made explicit already from the signal formation, meaning that we could express untimed signals as `S [a]`, and justify the format with the above semantic.

We could redefine `(-$-)` as:

    (-$-) :: ([a] -> b) -> (Int, S [a]) -> S b

Thus the pattern for a 3-input `comb` becomes:

    comb3 (c1, c2, c3) p f s1 s2 s3 
      = check p $ f -$- (c1, s1) -*- (c2, s2) -*- (c3, s3)
      :: (Int, Int, Int) -> Int -> ([a] -> [b] -> [c]) -> S [a] -> S [b] -> S [c]

Now `cat` is replaced with `check` which is clearly a utility. It does not concatenate the result, but it checks if the production rate is OK. 

|      |      |
| ---- | ---- |
| Pros | * format justified by the untimed MoC semantics (partition = same tag) |
|      | * the "post-action" atom becomes a "post-checking" utility | 
| Cons | * still ugly |
|      | * still cannot create complex patterns due to the mandatory tupling of signals with parameters |

### Alternative 3

This format uses type-level parameters to specify production/consumption rates and it has been favoured until now. The idea is to replace lists (which are structures of unknown length) with fixed-size vectors, basically inferring a-priori knowledge of production/consumption rates directly from the functions (left side of the atom operands), rather than tupling parameters to signals.

Again, the definition of `(-$-)` becomes:

    (-$-) :: (Nat s) => (FSVec s a -> b) -> S a -> S b

And the pattern for a 2-input `comb`:

    comb2 f s1 s2 
      = cat $ f -$- s1 -*- s2
      :: (Nat s1, Nat s2, Nat p) => (FSVec s1 a -> FSVec s2 b -> FSVec p d) 
                                    -> S a -> S b -> S d

We still have a `cat` atom which concatenates the result signal, but this time it does not check for the correct production rate, since this is done by the type-checker.

|      |      |
| ---- | ---- |
| Pros | * got rid of the tupling problem. Complex patterns are possible |
| Cons | * still have the `cat` atom |
|      | * pretty difficult to pull this through implementing all MoCs as type classes using type families. Doable, but the atom signature becomes complicated |
|      | * only relevant for the SDF MoC. Other MoCs (e.g. CSDF) would be impossible to implement in the current conditions and with the current language limitations |

The last counter-argument is pretty strong not to continue developing into this direction...


### Alternative 4

This format combines alternatives 2 and 3. It justifies partitioning the signals as tokens of fixed-size vectors why invoking the partial order of tags. So we would get the "perfect" form: 

    (-$-) :: (Nat s1, Nat s2) => (FSVec s1 a -> b) -> S (FSVec s2 a) -> S b

thus the 2-input `comb` looks very much like the beautiful timed one: 

    comb2 f s1 s2 = f -$- s1 -*- s2
      :: (Nat c1, Nat c2, Nat s1, Nat s2, Nat p) => (FSVec c1 a -> FSVec c2 b -> FSVec p d) 
                                       -> S (FSVec s1 a) -> S (FSVec s2 b) -> S (FSVec p d)

As you can see, we sacrifice simple pattern instantiation for ugly signature.

|      |      |
| ---- | ---- |
| Pros | * perfect constructor patterns. Respects atom principles |
|      | * no need for parasitic utilities |
| Cons | * a HELL to pull this through implementing all MoCs as type classes using type families |
|      | * still... only relevant for the SDF MoC. Actually it is too specific to SDF |

Although this format is absolutely perfect for SDF, it is too specific, rendering all implementation effort in vain, since our target is to find the _most general_ for the atoms could take to cover _all_ MoCs.

### Alternative 5

Since alternative 4 showed us the beauty of passing all parameters through the function argument (left side of the atom operator). At least it opened a clear development direction: in order to maintain atom patterns as they currently are, we need to adopt this approach. 

Another very important observation is that vectors are _just practical choices to represent simultaneous actions on multiple tokens_, and we should not be so orthodox about using them. Another way to represent multiple tokens would be... multiple arguments. 

So the question is: would it be possible to represent the pattern implemented using alternative 1:

    p f s1 s2 = cat 1 $ f -$- (3, s1) -*- (2, s2) :: ([a] -> [b] -> [c]) -> S a -> S b -> S c

as

    p f s1 s2 = f -$- s1 -*- s2 :: (a -> a -> a -> b -> b -> c) -> S a -> S b -> S c

A first rough set of tests in this direction seem to be positive. For simplicity, we consider `S a` as being `[a]` in the following testbench:

    apply f (x:xs) = (f x, xs)
    apply _ []     = error "TODO!"

    eat (f,x:xs) = (f x, xs)
    eat (_,[])   = error "TODO!"

    consume1 f = apply f
    consume2 f = eat . apply f
    consume3 f = eat . eat . apply f
    {- and so on... -}

    comb f xs = [fst r] ++ (comb f (snd r))
      where r = f xs

As you can see `comb` is absolutely unaware of the number of parameters passed to its function, this factor being controlled by how many times we apply the function `eat`. So if we were to input in an interpreter:

    λ> comb (consume2 (+)) [1,2,3,4,5,6,7,8,9]

we would (almost) get:

    [3,7,11,15]

(actually there is a `TODO!` error after the `15`, you can imagine why).

Studying the type signature looks also promising:

    λ> :t comb (consume2 (\a b c -> a + b + c))
    comb (consume2 (\a b c -> a + b + c)) :: Num a => [a] -> [a -> a]
    λ> :t comb (consume3 (\a b c -> a + b + c))
    comb (consume3 (\a b c -> a + b + c)) :: Num a => [a] -> [a]
    λ> :t \f -> comb (consume3 f)
    \f -> comb (consume3 f) :: (a1 -> a1 -> a1 -> a) -> [a1] -> [a]

More tests need to be done, and at this point it is questionable how versatile this method is when considering MoCs with dynamic rates (e.g. CSDF)

### Alternative 6 

Walking along the same lines as the previous alternative, we try something less "daring". While the previous tests offered a glimpse into a perfect form where the format of the passed function it totally decoupled from any practical workarounds such as lists/vectors (i.e. just tokens as arguments), it also raised questions regarding its flexibility in a strict-typed language such as Haskell. 

"Less daring" implies that we still use lists as the basis for function computation (since lists have a fixed type, while their content is dynamic), while systematically wrapping any static parameter inside the passed function so that the atom above can access it and act accordingly. Thus

    ([a] -> b)    =becomes=>    ([a] -> (b,Int))

so that the synch atom has access both to the result of the function application, and the needed static parameter.

As before, let's implement a simple testbench (again, representing `S a` as `[a]`):

    wrap :: Int -> ([a] -> b) -> [a] -> (b, Int)
    wrap c f x = (f x, c)

    (-$-) :: ([a] -> (b, Int)) -> [a] -> [b]
    (-$-) _ [] = []
    (-$-) f s = let c   = snd $ f x'
                    x'  = take c s
                    xs' = drop c s
                in [fst $ f x'] ++ f -$- xs'

    (-*-) :: [([a] -> (b, Int))] -> [a] -> [b]
    [] -*- _ = []
    _ -*- [] = []
    (-*-) (f:fs) s = let c   = snd $ f x'
                         x'  = take c s
                         xs' = drop c s
                     in [fst $ f x'] ++ fs -*- xs'

So far so good... testing:

    λ> let test x = [head x]
    λ> (\x -> wrap 4 test x) -$- [1,2,3,4,5,6,7,8]
    [[1],[5]]
    λ> let wrap2 (c1,c2) f = wrap c1 (\x -> wrap c2 (f x))
    λ> :t wrap2 
    wrap2 :: (Int, Int)
          -> ([a] -> [a1] -> b) 
          -> [a] -> ([a1] -> (b, Int), Int)
    λ> let test2 x y = [head x + head y, last y - last x]
    λ> (wrap2 (2,4) test2) -$- [1,2,3,4,5,6,7,8] -*- [1,2,3,4,5,6]
    [[2,2],[8,2]]

Seems to be right. Now trying to include the "post-checking" utility into the concoction:

    check p x | length (fst x) /= p = error "Wrong production"
              | otherwise           = x

and testing:

    λ> let wrapWithCheck2 (c1,c2) p f = wrap c1 (\x y -> check p (wrap c2 (test2 x) y))
    λ> :t wrapWithCheck2 
    wrap2 :: (Int, Int)
          -> ([a] -> [a1] -> b) 
          -> [a] -> ([a1] -> (b, Int), Int)
    λ> (wrapWithCheck2 (2,4) 2 test2) -$- [1,2,3,4,5,6,7,8] -*- [1,2,3,4,5,6]
    [[2,2],[8,2]]    
    λ> (wrapWithCheck2 (2,4) 3 test2) -$- [1,2,3,4,5,6,7,8] -*- [1,2,3,4,5,6]
    [*** Exception: Wrong production

Perfect! So it _IS_ possible to wrap pretty much anything to the left side of the atom (static or dynamic). Of course, the format is less than pretty, and it is by far engineering, but at least we we can hide the gritty details underneath some friendly higher-order functions, and it proves the initial atom assumption: to change the execution and synchronization semantics of a system only the atoms need to change, the system graph (i.e. atom patterns) remains the same, regardless of the MoC.