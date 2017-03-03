This log page documents the work done towards understanding the consequences of tags in a CT systems.

# History & problem statement

During the implementation of the FFT example (currently in the [skel-examples](/forsyde/forsyde-atom/tree/skel-examples) branch) that `CT.delay` does not behave as expected. Namely the `-&-` atom, instead of "phase-shifting" the signal, as it was expected to do, it merely displaced all tags in a signal. This way, a `CT.delay` instead of modeling the behavior of a capacitor for example in analog circuits, or a register in digital circuits, it merely models an "ON/OFF" switch, while the functions transported (`func :: Time -> a`) remain the same. 

In the case of the FFT example, the delay chain did not grant the different samples of the signal at a different point in time, but rather the same sample value in all inputs. Thus the output for an FFT modeled with CT signals showed approx. `\_ -> 0` on all bins which, in hindsight, IS the proper behavior considering the inputs.

As an immediate action, the definition of the `-&-` atom was changed from

    (CT t _) -&- xs = (\(CT t1 v) -> CT (t1 + t) v) <$> xs

to 

     _       -&- NullS = NullS
    (CT 0   _) -&- xs = xs
    (CT phi _) -&- xs = shift <$> xs
      where shift (CT t f) = let f' x = f (x-phi)
                             in CT (t+phi) f'

The new definition _alters_ the functions `f` in order to manifest the desired behavior (i.e. true phase-shifting of an analog signal). While functionally correct, as seen in the report for the FFT system, this comes with a high price in performance, as each delay increases the computation complexity with at least a quadratic factor (if not exponential if we consider the chaining effect), due to the fact that for each value evaluation, the new form of the function must be computed. 

**Note**: based on my measurements, I (intuitively) think that lazy evaluation makes things worse than helping, since it seems that for each point in time we try to evaluate a signal to a value, the interpreter/compiler has to reduce the whole function graph which chains the effects of previous delays. 

# Solution formulation

This problem raised [issue #26](/forsyde/forsyde-atom/issues/26), which is currently being treated. 

A solution starts from the premise that signals "have always happended" and "will always happen", and it is a matter of "when we observe them" to capture them as tagged events.  This observation leads to interpret CT events as being functions of type `f(t_0 + deltaT)`, where `t_0` captures the time which is invariant (- to + infinity), whereas `deltaT` captures the "initial phase". 

If we are able to capture the initial phase in the tag system, the representation will still be correct if not more representative for analog modeling, while the computation complexity will presumably increase linearly (one extra operation per delay, and one extra operation per evaluation to value) instead of exponentially.

# Solution implementation

Following the lines of the previous section, here is how the new CT event is defined:

    data CT a  = CT { tag :: Time, phase :: Time, func :: Time -> a }

The phase is now part of the tag system. As before, `tag` captures the time instant when the event occurred (i.e. the function started being observed), whereas `phase` captures the relative delay. 

We assume that initially all phases in a signal are set to 0, i.e. the signal has not been altered yet. The `-&-` atom simply becomes:

    (CT d _ _) -&- xs = fmap (\(CT t p v) -> CT (t + d) (p - d) v) xs

whereas the evaluation of an event at time `t` is now performed with:

    eval t (CT _ p f) = f (t+p)