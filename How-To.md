Please add your own tips and tricks!

## Reuse subpatterns in other patterns

```clojure
(m/defsyntax ending-with [end]
  ['_ '... end])

(m/rewrite [1 2 3 4 5]
           (ending-with ?x)
           ?x)
;;=> 5

(m/rewrite [:a :b [1 2 3]]
           [:a :b (ending-with ?x)]
           ?x)
;;=> 3
```

## Tokenize a sequence

```clojure
(m/rewrite [1 2 3 0 4 5 6 0 7 8 0 9]
  (m/with [%split (m/or [!xs ..!n 0 & %split]
                        [!xs ..!n])]
    %split)
  [[!xs ..!n] ...])
```

## Get all keys and values from a map

```clojure
(m/match {1 2 3 4 5 6}
         {& (m/seqable [!ks !vs] ...)}
         [!ks !vs])
```
