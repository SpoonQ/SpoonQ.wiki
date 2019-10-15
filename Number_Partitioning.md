`N=2`

```
type group A | B
group [ @N_1, @N_2, @N_3, @N_4 ] : p

minimize {
	1 : @N_1 == A
	-1 : @N_1 == B
	2 : @N_2 == A
	-2 : @N_2 == B
	3 : @N_3 == A
	-3 : @N_3 == B
	4 : @N_4 == A
	-4 : @N_4 == B
}

solve(p)
print(p)
```

`N=3`

```
type group A | B | C
group [ @N_1, @N_2, @N_3, @N_4, @N_5 ] : p

minimize {
	1 : @N_1 == A
	-1 : @N_1 == B
	2 : @N_2 == A
	-2 : @N_2 == B
	3 : @N_3 == A
	-3 : @N_3 == B
	4 : @N_4 == A
	-4 : @N_4 == B
	5 : @N_5 == A
	-5 : @N_5 == B
}

minimize {
	1 : @N_1 == A
	-1 : @N_1 == C
	2 : @N_2 == A
	-2 : @N_2 == C
	3 : @N_3 == A
	-3 : @N_3 == C
	4 : @N_4 == A
	-4 : @N_4 == C
	5 : @N_5 == A
	-5 : @N_5 == C
}

minimize {
	1 : @N_1 == B
	-1 : @N_1 == C
	2 : @N_2 == B
	-2 : @N_2 == C
	3 : @N_3 == B
	-3 : @N_3 == C
	4 : @N_4 == B
	-4 : @N_4 == C
	5 : @N_5 == B
	-5 : @N_5 == C
}

solve(p)
print(p)
```