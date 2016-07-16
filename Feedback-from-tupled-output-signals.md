There seems to be a subtle formal issue arising from the infamous tuples in Haskell which clashes with the MoC / tagged signal theory. Up until now I feel that ForSyDe has "hidden" it through practical workarounds or ignored it because it "just works" in the context of some MoCs.

**Background**

A practical decision in ForSyDe (and other methodologies since Reekie) was implementing the processes `zip` and `unzip`. It is no surprise that I have always been sceptical about them and considered them "parasitic" as part of a modern design framework. Before rushing into downgrading them as mere "utilities" rather than processes, let me explain what their _real_ purpose is. Considering the generic notation for type constructors as `S` for signal, `e` for event, `t` for tag and `v` for value, this is what we can affirm:

 * `zip` performs the following transformation upon signals:

    ```
    (S (e (t, v1)), S (e (t, v2)), ...) -> S (e (t (v1, v2, ...)))
    ```

    In other words, it make one bundle-thingy from multiple signals, cramming up all values having the same tag into a single event. For timed signals where `forall t1, t2 . t1 < t2 || t2 < t1`, the type translation seems straightforward: n-tuple to n-tuple. But for untimed signals where `forall t1, t2 . t1 <= t2 || t2 <= t1` it is not the case any more, and we use lists/vectors as practical workarounds.

 * `unzip` is the inverse transformation:

    ```
    S (e (t (v1, v2, ...))) -> (S (e (t, v1)), S (e (t, v2)), ...)
    ```

    So, to continue from the same point, it "builds back" well-defined signals (i.e. `S (e (t, v))`) from these bundle-thingies which IMHO are not really signals (as described by Lee in the tagged signal model). 

So ForSyDe-Atom starts from the idea of eliminating these processes and incorporating them in operator descriptions. This philosophy lead into accepting `comb` and `delay` as the only valid atom _processes_ (i.e. signal-to-signal transformations) and all other process constructors being compositions of them (i.e. between any two atoms is a well-defined signal). I am trying to push the idea forward, up to the point to avoid using tuples as data typea altogether (since they're only trouble), and replace them with the more powerful curried notation. This is extremely promising at least on paper.

**Problem**

So far so good... All worked fine until I realized that I am violating my own assumptions. For example, in [this commit](https://github.com/forsyde/forsyde-atom/commit/1047caa648bb2bc7d1a65851fa4a99803e6440e7) of the [dev branch](https://github.com/forsyde/forsyde-atom/tree/dev), I am defining `scanld12` as:

```
scanld12 :: ((b1, b2) -> a1 -> (b1, b2)) -> e (t, (b1, b2)) 
            -> S (e (t, a1)) -> (S (e (t, b1)), S (e (t, b1)))
scanld12 ns i s1 = (st |||<)
  where st = i -&>- comb21 ns st s1
```

It is good, the input and output signals are well-defined... wait a minute! Between the delay and the comb I am using a "bundle-thing" of `(b1, b2)`, which is definitely not a well-formed signal. I had to implement SDF to realize that this is not correct, as with timed MoCs it is so convenient that these bundles unrwrap so nicely (take the example of `|||<` which is just a triple functor).

**Attempt 1**

Ok, time to split the outputs and feed them back to the input separately. So annoying that multiple function outputs need to be expressed as tuples, but I have no choice... This means that I need to define some new tuple utility operators (code currently on private fork; link not available yet):

```
(<>) :: f -> (a1, a2, ...) -> f -> a1 -> a2 -> ...              -- a currying operator
($$) :: (f1, f2, ...) -> (a1, a2, ...) -> (f1 a1, f2 a2, ...)   -- an application operator
(-&>>-) = ($$) (delay, delay)
```

`scanld12` becomes:

```
scanld12 :: (b1 -> b2 -> a1 -> (b1, b2)) -> (e (t, b1), e (t, b2)) 
            -> S (e (t, a1)) -> (S (e (t, b1)), S (e (t, b1)))
scanld12 ns i s1 = st 
  where st = i -&>>- (comb32 ns <> st) s1
```

Great, I have well-formed signals between atoms, everything compiles and it's just dandy! Let's run the tests... wait! This particular process deadlocks! But why?

Digging a bit into how the evaluation is done, it is easy to notice that the self-referential function expects an fully-evaluated kernel to build a recursive structure from (check R. S. Bird - Theory of Lists). A recursive structure meaning a signal... but we generate a tuple of signals which we then feed to generate the next element... do you see what's wrong here? A _tuple_ of signals needs all its elements fully evaluated to be useful, so it waits for the signals to be evaluated... but the signals wait for the tuple to be evaluated... and so on and so forth.

So the conclusion is no, we cannot use tuples of signals to feed back into generators.

(to be continued...)