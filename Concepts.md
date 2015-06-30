Here is listing of are all concepts in Combo. They answer to questions:

* what is the structure of the component? (`units`)
* how elements of the structure react to each other? (`behavior`)
* how to render this structure? Maybe simply iterate over units and render them as children of `div` or make some additional `div` tags wrapping some units? (`layout`)
* how to initiate state of combo component? (`initialization`)
* how to update state after combo component has been mounted? (`extern`)
* how to return state from combo to the app? (`commit`)

```clojure
(require '[combo.api :as combo])
...
(om/build combo/view app
  {:opts {:behavior behavior
          :units units
		  :layout combo/bootstrap-layout
		  :commit commit
		  :extern extern}})
```

**Layout** is about how to render Combo. It consists of 2 methods:

- `render`: render combo. For example, default implementation
([combo.core/default-layout](https://github.com/ilshad/combo/blob/master/src/combo/core.cljs#L13))
iterates over all units from spec and renders them as children of `div` node.
- `control`: modifies spec for each unit. For example, 
[combo.layout.bootstrap/bootstrap-layout](https://github.com/ilshad/combo/blob/master/src/combo/layout/bootstrap.cljs#L7)
wraps some units into `div` with class `form-group` and adds class
`form-control`, so you do not have to specifiy this class in the spec.

**Commit** is about taking value from combo to outside. Default
implementation is
[combo.core/default-commit](https://github.com/ilshad/combo/blob/master/src/combo/core.cljs#L20).
It tries to:

- use core.async channel passed as `:commit` option into combo,
- update cursor passed to `om/build`.

**Extern** is about how to update combo after mounting. Default
implementation is [combo.core/default-extern](https://github.com/ilshad/combo/blob/master/src/combo/core.cljs#L41).