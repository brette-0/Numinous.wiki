The Database class contains the methods regarding the entire symbol database during assembly. The Database contains `ObjectToken` in scopes, an `ObjectToken` looks like:
```cs
// members
AccessLevels      level
ObjectTokenFlags  flags
object            data
AssembleTimeTypes type
bool constant
bool defined

ObjectToken()
ObjectToken(ObjectToken ctx)
```

For scripting variables, `const` is a limitation for code clarity and in the case of lazy definition (`const int`) a requirement to qualify for uhla's code practice requirements. For runtime variables its `RODATA` declaration and ensures the target is emplaced in ROM at the PC currently interpreted instead of a ram reservation. `const` members may not contain variables in their definition, but may include lazily defined constants or the result of interpolated defines.

If the member is marked as undefined (where `defined` is false) it was because since the last time it was prompted to be evaluated it failed due to a reference left undefined. We permit this until we reach a situation where the engine cannot function without a definition. For example, branching in evaluation or code flow or certain use with pragmas. An undefined variable may have any type it was declared with, an undefined variable does not contain null but rather the query evaluated as much as it could have been at that step.

Certain issues like lazily defined scripts are not an issue, because all lazily defined members MUST resolve to either a runtime member or a constant integer that uses runtime member location as a component in its resolution. This ensures a safe, semantically sound, practical, linearly chronological definition absolved of 'assembler magic/entropy' based definitions. 

Members may be declared as type `UNDEFINED` when declared but not defined, this is because runtime components are *non-uniform*. Members of type `TABLE` and `RT` are, but code containing members such as `PROC` and `BANK` are not and are doubtlessly runtime members with location. Members such as `REG` and `FLAG` do not count as runtime as their dynamicity is purely assembly scripting technology. `UNDEFINED` type members may be provided the type `const int` only once post referral such as long as they depend on a runtime member. 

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

The only case in which a lazy definition can be performed is in which the offset of the lazily defined target is a runtime offset, meaning it can be memory, read only data such a tables or code. The only case in which we permit lazily defined objects being constant int (not having a runtime location) is when the lazily defined constant int itself is unevaluable due to a lazily definition, the dependency in this logic permits lazily defined members to require a 'runtime component' - we permit this because it will improve code clarity, but also ensures alignment with our principles and limitations.