The **"Lean and Mean" Melon API** is a variant of melon that removes bloat when you want to write entirely new apps. To use it, add `DG_MELON_LEAN_AND_MEAN` to your compiler defines.

## Why?

Melon is partly a personal educational project, and sometimes I would like to do things like having more than one algorithm for a given job. For example, it would be nice to have more than one pseudorandom number generator in order to learn how certian algorithms work.

But as a user of a PRNG, you most likely do not care if I use XORShift or a Whateverthefuckitscalled Twister and would actually find it harder to work with given the choice.

The comprimise is actually quite simple: if you define `DG_MELON_LEAN_AND_MEAN` then you will only get one algorithm compiled in your binary and it will be behind a generic function, like `DgRandomUInt32()`.

However, if you don't, then you will get a full set of algorithms, and while generically named functions still exist, they might have extra parameters to control the exact algorithm to use.