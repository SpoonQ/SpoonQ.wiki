```
type group A | B
group [ @NODE_1, @NODE_2, @NODE_3, @NODE_4, @NODE_5 ] : p

minimize {
	1 : @NODE_1 == @NODE_2
	1 : @NODE_1 == @NODE_3
	1 : @NODE_2 == @NODE_4
	1 : @NODE_4 == @NODE_5
}

solve(p)
print(p)
```

```
type group A | B | C
group [ @NODE_1, @NODE_2, @NODE_3, @NODE_4, @NODE_5, @NODE_6, @NODE_7, @NODE_8 ] : p

minimize {
	1 : @NODE_1 == @NODE_2
	1 : @NODE_1 == @NODE_3
	1 : @NODE_1 == @NODE_5
	1 : @NODE_1 == @NODE_6
	1 : @NODE_1 == @NODE_8
	1 : @NODE_2 == @NODE_4
	1 : @NODE_2 == @NODE_5
	1 : @NODE_2 == @NODE_7
	1 : @NODE_3 == @NODE_4
	1 : @NODE_3 == @NODE_5
	1 : @NODE_3 == @NODE_6
	1 : @NODE_3 == @NODE_8
	1 : @NODE_4 == @NODE_5
	1 : @NODE_4 == @NODE_7
	1 : @NODE_5 == @NODE_7
	1 : @NODE_6 == @NODE_7
}

solve(p)
print(p)
```