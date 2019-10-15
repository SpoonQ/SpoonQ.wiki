```
type colored := yes | no
colored [ @v1, @v2, @v3, @v4, @v5, @v6, @v7, @v8 ] : vertices

# O : joint, X : disjoint
# 1 2 3 4 5 6 7 8 v
#   X X O X X X X 1
#     X X O X X X 2
#       X X X X X 3
#         O X X X 4
#           X O X 5
#             X X 6
#               X 7

@v1 == yes, @v4 == yes
@v2 == yes, @v5 == yes
@v4 == yes, @v5 == yes
@v5 == yes, @v7 == yes

minimize {
	1 : @v1 == yes
	1 : @v2 == yes
	1 : @v3 == yes
	1 : @v4 == yes
	1 : @v5 == yes
	1 : @v6 == yes
	1 : @v7 == yes
	1 : @v8 == yes
}

solve(vertices)
print(vertices)

# output:
#  @v1 = yes
#  @v2 = yes
#  @v3 = no
#  @v4 = yes
#  @v5 = yes
#  @v6 = no
#  @v7 = yes
#  @v8 = no
#  energy:  5
```