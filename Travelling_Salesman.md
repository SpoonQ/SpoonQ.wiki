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

# output:
#  @BC = 3
#  @YK = 1
#  @NW = 2
#  @AB = 4
#  @SK = 5
#  energy:  2.9000000000000004
```