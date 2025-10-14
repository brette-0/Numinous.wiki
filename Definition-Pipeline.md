Members are static typed objects with case sensitive aliases. When declaring a runtime variable, we declare a struct containing endian, width and index values for the scripting language. Only constant integers may be lazily defined as lazy definitions must be a result of runtime environment location, therefore they must be `RODATA` pointers.

Typical declaration can look like 
```c
int foo              // declaration of null containing assemble time int 'scripting variable' object
const int foo = 2    // declaration & definition of an assemble time int 'scripting constant' object
u8 foo               // reservation of memory with assemble time struct
const u8 foo         // declaration of rodata
u8 foo[]             // declaration of length unspecified array of runtime type in memory
int foo[][2]         // declaration of higher dimension array with lengths specified where required
const u8 foo[]       // rodata array
foo = 3              // redefinition of non-constant
foo += 1             // mutation of non-constant

foo:                 // label declaration (component of non-uniform runtime structs)
```

Constants must be defined when declared as their type cannot change, to set a constant to null simply use `const type alias = null`. Variables that are defined with `type alias` without a definition are automatically defined as `null`. The Evaluation algorithm will convert all non-constant members to constant clones of the member to ensure chronological consistency with lazy definition resolve. Since the only permitted undefined members are constant integers we can check for any object related issues ahead of time.

The only case in which a lazy definition can be performed is in label declaration like so:
```
lda MyTable, x


const u8[] MyTable {
   table_contents
}
```
or
```
jsr MyProc

proc MyProc {
    // code
    rts
}
```
or
```
jsr MyProc.MyInner

proc MyProc {
   MyInner:
      // code
      rts
   rts
}
```

<Add more later>