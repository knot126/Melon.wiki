The only thing that's really wrong with C is that code gets repeated a lot *and* we have to write it. If either of those things weren't true (while still maintaining runtime performance), then this wouldn't be a problem. But it is. And template systems make that a bit less painful.

## Design

I think there is some quote from Bjarne Stroustrup or Rob Nystrom that alludes to the fact that template languages are almost always ugly because they grew naturally. I think that should probably be kept in mind.

So what will we probably need it to do?

 * Generic types: e.g. `TYPE *TYPE ## Dot(TYPE a, TYPE b);`
 * Which should probably have a way to handle templates:
```cpp
@template(typename TYPE, int NUM)

typedef struct TYPE {
    union {
        float data[NUM];
        @each_entry(float, {'x', 'y', 'z', 'w'}, NUM)
    };
} TYPE;
```

> **TODO: How to handle x, y, z alias?**
> 
> For here: `@each_entry(array, max)` -> creates an anonymous struct with entries named after the elements in order, with at most NUM entries

Of course, these things are already very similar to the macros in the C preprocessor, just slightly more contextual and more cleanly implemented.