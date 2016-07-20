There seems to be a subtle formal issue arising from the infamous tuples in Haskell which clashes with the tagged signal theory. Up until now ForSyDe has chosen practical workarounds which are not in line with the atom assumption. This page tries to analyse this case.

**Background**

A practical decision in ForSyDe (and other methodologies since Reekie) was implementing the processes `zip` and `unzip`. It is no surprise that I have always been sceptical about them and considered them "parasitic", i.e. not implementing MoC semantics. Before rushing into downgrading them as mere "utilities" rather than processes, let me explain what their _real_ purpose is. Considering the generic notation for type constructors as `S` for signal, `e` for event, `t` for tag and `v` for value, this is what can be affirmed:

 * `zip` performs the following transformation upon signals:

    ```
    (S (e (t, v1)), S (e (t, v2)), ...) -> S (e (t (v1, v2, ...)))
    ```

    In other words, it make one bundle of values from multiple signals, grouping all values having the same tag into a single event. For timed signals where `forall t1, t2 . t1 < t2 || t2 < t1`, the type translation is straightforward: n-tuple to n-tuple. But for untimed signals where `forall t1, t2 . t1 <= t2 || t2 <= t1` it is not the case any more, thus values whose event has the same tag originating from the same signal are further grouped into lists/vectors. Both these are, again, practical design decisions.

 * `unzip` is the inverse transformation:

    ```
    S (e (t (v1, v2, ...))) -> (S (e (t, v1)), S (e (t, v2)), ...)
    ```

    So, to continue from the same point where `zip` left, it "builds back" signals where each event has only one value (i.e. `S (e (t, v))`). I shall call them "well-defined signals".

So ForSyDe-Atom starts from the idea of eliminating processes like the ones above and incorporating them in operator descriptions. This philosophy lead into accepting `comb` and `delay` as the only valid atom _processes_ (i.e. signal-to-signal transformations) and all other process constructors being compositions of them (i.e. between any two atoms is a well-defined signal). I am trying to push the idea forward, up to the point to avoid using tuples as data type altogether, and replace them with the more powerful curried notation. This is extremely promising at least on paper.

**Problem**

So far so good... All worked fine until I realized that my design decision up to [this commit](https://github.com/forsyde/forsyde-atom/commit/1047caa648bb2bc7d1a65851fa4a99803e6440e7) of the [dev branch](https://github.com/forsyde/forsyde-atom/tree/dev) are violating my own assumptions. For example, `scanld12` is defined as:

```
scanld12 :: ((b1, b2) -> a1 -> (b1, b2)) -> e (t, (b1, b2)) 
            -> S (e (t, a1)) -> (S (e (t, b1)), S (e (t, b1)))
scanld12 ns i s1 = (st |||<)
  where st = i -&>- comb21 ns st s1
```

The input and output signals are well-defined... but! Between the delay and the comb I am using a "bundled value-signal" of `(b1, b2)`, which is definitely not well-formed. I had to implement SDF to realize that this is not correct, as with timed MoCs it is so convenient that these bundles unwrap so nicely (take the example of `|||<` which is just a triple functor).

In order to treat this non-conformance with the atom definition, [issue #7](https://github.com/forsyde/forsyde-atom/issues/7) has been opened.