Members are static typed objects with case sensitive aliases. When declaring a runtime variable, we declare a struct containing endian, width and index values for the scripting language. Only constant integers may be lazily defined as lazy definitions must be a result of runtime environment location, therefore they must be `RODATA` pointers.

Constants must be defined when declared as their type cannot change, to set a constant to null simply use `const type alias = null`. Variables that are defined with `type alias` without a definition are automatically defined as `null`. The Evaluation algorithm will convert all non-constant members to constant clones of the member to ensure chronological consistency with lazy definition resolve. Since the only permitted undefined members are constant integers we can check for any object related issues ahead of time.

The only case in which a lazy definition can be performed is in label declaration like so:
```
lda MyTable, x


const u8[] MyTable {
   table_contents
}
```

<Add more later>