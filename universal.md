---
title: On the lightness of universal hashing
---

[Universal hashing](https://en.wikipedia.org/wiki/Universal_hashing) is very different than deterministic, [PRF](https://en.wikipedia.org/wiki/Pseudorandom_function_family)-based hashing. Recall that in PRF-based hashing, one deals  with a fixed function with strong mixing properties. In this blog post, we're talking about non-cryptographic hashing, such as truncated MD5, Murmurhash3, or esoteric and bespoke ad-hoc ADD, ROT and trunc() loops. 

In contrast to PRF-based hashing, universal hashing relies on a _set_ of mappings - it's not a single function. The idea is to choose a random map on each hashing run. The interesting thing here is: unlike PRFs, each of those maps is a well-behaved and pretty regular function. The idea is to _randomly choose_ one of the mappings and it's the random choice that provides the properties expected from a hashing procedure (a difference in the inputs is detected in the output). 

In this blog post, we discuss shed some light on the universal hashing definition and close with an research question: what structure can be embedded in universal hash families. Let's start by looking at how one could build a toy universal hash.

### A toy universal hash

Suppose the toy universal hash function maps `{0,.. 7}` to just `{0,1}`. As mentioned, there are going to be multiple mappings in our universal hashing set and on each hash application, a mapping is chosen randomly from the set. In practice, parties share a randomly generated key stream which determines the mapping choice. 

But what properties do we want from the mappings, individually? Recall that the the very goal of hashing is to detect differences in the input and avoid collisions. Since we're changing the function on each hash, that means that the required property is: for every fixed input pair, the number of mappings under which the pair collides is low. Recall the basic [definition](https://en.wikipedia.org/wiki/Universal_hashing) of universal hashing from Wikipedia:

<p align="center"> <img src="other-pics/universal/universal.png" alt="First Image" width="90%"> </p>

Let's try to build a mapping set with that property:

```
   0 1 2 3 4 5 6 7
f0 0 0 0 0 1 1 1 1 
f1 0 1 0 1 0 1 0 1
f2 1 1 0 0 1 1 0 0
f3 1 0 1 1 0 0 1 0
```
Rationale:

* As for `f0`, we picked the most obvious choice, there's nothing interesting about it
* As for `f1`, whichever elements collided in `f0` should be "split" by `f1`
* The remaining functions attempt to "split" pairs that collided by past mappings.

As mentioned, the goal here is to avoid concentration of collisions in one pair. We don't have much option as the output set is just 0 and 1, so we have to tolerate some repetitions anyway. It isn't super easy to do this by hand as new functions come in, but we end up with a table like that above. We won't spend time getting to an actual universal family -  - it's clear it can be done. Rather, we'd like to discuss some conceptual things here.

### Row-wise table extension

In the past section, we proceeded to build the universal hashing family by adding table rows one by one. Viewed as a game in which rows are added one by one progressively, universality becomes a problem of _balancing the past accumulated collision scores_ for every pair of columns. When you add a new row, you should not accumulate more collisions than allowed for any of the columns. 

```
   0 1 2 3 4 5 6 7
f0 0 0 0 0 1 1 1 1 
f1 0 1 0 1 0 1 0 1
f2      ...
f3      ...
```

Question: should rows be "balanced" in the sense that there's the same amount of 0s and 1s in each row? Consider otherwise: a single row corresponding to `f_k` is all-zero (take the extreme). That means that a missed opportunity to "split" certain input pairs. They _could_ have been split, but now you've worsened the collision score. It's up to `f_k+1, .. f_n` to make sure that the collision score isn't above the threshold.

Looking at the row-wise function addition game as a per-pair collision score balancing game, having unbalanced rows meeans a wasted opportunity to keep the score in check. Roughly, poor choices in constructing the first `k` functions can increase the minimum number of functions required to complete a universal hash family. 

### Column-wise table extension

Now let's consider building the universal hash table column-wise.

```
   0 1 2 3 4 5 6 7
f0 0 0 0
f1 0 1 0    ...
f2 1 1 0    ...
f3 1 0 1 
```

Consider adding the column that corresponds to input `k`. At that point, collision patterns for inputs `0,... k-1` are already complete. They're not affected by column `k`. Generally, whether there's too many collisions concetrated at a pair `(i,j)` for `i,j <= k-1` is already determined and cannot be changed by adding new columns.

The newly added column `k` must be such that the number of functions that collide each single `(k,i)` pair is kept low (for `i<=k-1`). Possible column populations are fully dependent on what's already in the table. They may be difficult to satisfy simultaneously, but whatever is in column `k` cannot add disturbances in already established collision patterns. 

On the question whether columns must be balanced: that's related to the notino of "uniform" hash families in which any hash output is equally likely. Uniformity does not imply column-wise balancedness. In practice, since universal hashing families are built using algebraic operations over large words, where each mapping depends on a parameter, something close-to column-wise balancedeness is reached. 

### Universality and constraint propagation

Let's go back to the definition of universality and look at them from a purely `n x m` table perspective. What effect do these conditions have on the board? 

Consider a correctly populated universal set family table. Change a value in column `k`; the universality condition may now no longer hold. The number of collisions for some `(i,k)` may be overflow. We have to go and correct column `i`, which in turn may cause an avalanche of changes, ending with a whole different universal mapping set. Without diving into too many details, it's likely that there's some wiggle room for local changes, but at some point, we guess that keeping the table universal will cause avalanche effects. 

It's important to note that neither row-wise balancedeness nor column-wise balancedeness imply universality. Both of the properties do not imply it either. Universality and strong universality are about cross-column and cross-row properties of the table.

### Embedding structure in universal hashes

We end this blog post with a research question. It follows from previous discussion that there's space for filling out mapping tables in very different ways, while preserving universality. Conceivably, the mappings can be made to follow some structure. The very basic universal hash family `h_a,b(x) = a*x + b mod p` has affine structure and its difference behaves linearly (see the Wikipedia page for discussion on that specific hash family). 

PRF-based hashing doesn't have this "homomorphic" potential, it's the lightness of universal hash mappings that allows embedding structure into mappings. 

Closing notes:

* At least in theory, any type of homomorphism would make hashing computation more efficient, in the sense that given hashes for x and y, one may efficiently compute a third hash for a likely `t(x,y)`, based on the input distribution. Given the message distribution pattern, how about an automated procedure that constructs the hash family (using algebraic operations)? This certainly seems possible, but the real question is where could it find actual application. 
* It's fair to say that universal hashing did not really break into practice in the non-cryptographic world. It did break into cryptography where it's widely used (see the Poly1305 MAC). The hash map use-case does not really work well with universal hashing, as the hash keys should not change on each hash instance. One can think of choosing parameters per-table, per-run, but in practice, it's unclear that the benefits of that are powerful. Folks have been doing that anyway with non-universal  (randomize a RNG with a fixed seed and truncate at the end). 
