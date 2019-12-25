### [BCKW combinators](https://en.wikipedia.org/wiki/B,_C,_K,_W_system)
Ramda have the B, C, K and W from the [BCKW system](https://en.wikipedia.org/wiki/B,_C,_K,_W_system)

- B (composition) : [R.map](http://ramdajs.com/docs/#map) or [R.compose](http://ramdajs.com/docs/#compose) ✅ 
- C (flip) : [R.flip](http://ramdajs.com/docs/#flip) ✅ 
- K (known as [Prelude#const](http://hackage.haskell.org/package/base-4.10.1.0/docs/Prelude.html#v:const)) : [R.always](http://ramdajs.com/docs/#always) ✅ 
- W (duplication) : [R.unnest](http://ramdajs.com/docs/#unnest) ✅ 

### [SKI combinators](https://en.wikipedia.org/wiki/SKI_combinator_calculus)
Ramda have S, K and I from the [SKI system](https://en.wikipedia.org/wiki/SKI_combinator_calculus)
 
- S (substitution) : [R.ap](http://ramdajs.com/docs/#ap) ✅ 
- K (constant, also known as [Prelude#const](http://hackage.haskell.org/package/base-4.10.1.0/docs/Prelude.html#v:const)) : [R.always](http://ramdajs.com/docs/#always) ✅ 
- I (identity) :  [R.identity](http://ramdajs.com/docs/#identity) ✅ 

```js
// substitution
const S = curry((f, g, x) => f(x, g(x)));
```

### Other known combinators

- A (apply) : [R.call](http://ramdajs.com/docs/#call) (IMHO [R.apply](http://ramdajs.com/docs/#apply) is valid too) ✅ 
- T (thrush) : [R.applyTo](http://ramdajs.com/docs/#identity) ✅ 
- Y (fix-point) : [RA.Y](https://char0n.github.io/ramda-adjunct/2.23.0/RA.html#.Y) (fascinating one) ✅ 
- P (Psi, also known as [Data.Function#on](http://hackage.haskell.org/package/base-4.10.1.0/docs/Data-Function.html#v:on)) : :x:

```js
// Psi
const P = curry((f, g, x, y) => f(g(x), g(y)));
``` 

We can imagine a variadic arguments version of this one.

------------------------------
Study material - https://gist.github.com/Avaq/1f0636ec5c8d6aed2e45