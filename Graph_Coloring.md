```
type color red | orange |pink
color [@BC, @YK, @NW, @AB, @SK, @NV, @MT, @ON, @QB, @NB, @NS, @PE, @NL] : p
@BC != @AB, @BC != @YK, @BC != @NW
@YK != @BC, @YK != @NW
@NW != @YK, @NW != @BC
@AB != @BC, @AB != @NW, @AB != @SK
@SK != @AB, @SK != @NW, @SK != @MT
@NV != @NW, @NV != @MT
@MT != @NV, @MT != @SK, @MT != @ON
@ON != @MT, @ON != @QB
@QB != @ON, @QB != @NB, @QB != @NL
@NB != @QB, @NB != @NS
@NS != @NB
@NL != @QB

solve(p)
print(p)
```