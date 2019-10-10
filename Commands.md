# `type` command

`type` command defines a type.

```
type number := 1 | 2 | 3
number @N
```

In this example, we defined type `number` and hash `@N`, which is connected to type `number`.
Here, hash `@N` can take one of `1`, `2`, `3`.

The following code using operator `..` is the same meaning:
```
type number := 1 .. 3
number @N
```

In both case, the operator `:=` can be omitted.

# `const` command

`const` command binds an expression to an identifier.
Example:

```
const cities := [@A, @B, @C]
const num := 10
```

In the list, he operator `:=` can be omitted.

# `different` command

`different` command makes a constraint that given hashes should take different values.
Example:

```
type order := 1 .. 3
order [@A, @B, @C] : p
different(p)
```

In this example, the hashes `@A`, `@B` and `@C` will take different values.

# `minimize` command

`minimize` command generates a cost function to be minimized.

```
minimize {
	1 * 1 : (@I  == A, @II  == B) || (@I  == B, @II  == A)
	2 * 1 : (@I  == A, @II  == C) || (@I  == C, @II  == A)
	3 * 1 : (@I  == B, @II  == C) || (@I  == C, @II  == B)
	1 * 2 : (@I  == A, @III == B) || (@I  == B, @III == A)
	2 * 2 : (@I  == A, @III == C) || (@I  == C, @III == A)
	3 * 2 : (@I  == B, @III == C) || (@I  == C, @III == B)
	1 * 3 : (@II == A, @III == B) || (@II == B, @III == A)
	2 * 3 : (@II == A, @III == C) || (@II == C, @III == A)
	3 * 3 : (@II == B, @III == C) || (@II == C, @III == B)
}
```

A `minimize` command is consisted of colon-separated list of constant number and conditional expression.

Using cross-product-forming structure, this can be described as:

```
minimize* {
	1 : @I, @II
	2 : @I, @III
	3 : @II, @III
}=={
	1 : A, B
	2 : A, C
	3 : B, C
}
```

# `define` command

`define` command defines a macro.

```
const cities := [@BC, @YK, @NW, @AB, @SK]
type order := 1 .. len(cities)
order cities : p
define distance @A @B := (@A <-> @B || (@A == 1, @B == len(cities)) || (@A == len(cities), @B == 1))
different(p)
minimize {
	0.5 : distance @BC @YK
	0.2 : distance @BC @NW
	0.3 : distance @YK @NW
	0.4 : distance @BC @AB
	0.6 : distance @YK @AB
	0.7 : distance @NW @AB
	0.8 : distance @BC @SK
	0.9 : distance @YK @SK
	1.0 : distance @NW @SK
	1.1 : distance @AB @SK
}
solve(p)
print(p)
```

# `solve` command
# `print` command

# Connecting hashes to a type
