Look at behavior function more closely:

```
Behavior :: State, Message -> State, [Message]
```

If we'd drop second part of the output - `[Message]`, this function
becomes _reducer_ function. So we `reduce` with this function over
stream of input messages. We can cash this stream and revert state
to the past, or replay by reducing over stream from start.

Actually, _it is_ reducing over input messages, with the condition that
part of the result (output messages) is never used in the computations.

**Combo does state management with catamorphism over event stream.**
