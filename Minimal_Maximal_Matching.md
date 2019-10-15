```
type colored := yes | no
colored [ @e14, @e16, @e25, @e28, @e37, @e48, @e57 ] : edges

define oneof2 @a @b := (@a == yes, @b == no) || (@a == no, @b == yes)
define oneof3 @a @b @c := (@a == yes, @b == no, @c == no) || (@a == no, @b == yes, @c == no) || (@a == no, @b == no, @c == yes)

# O : joint, X : disjoint
# 1 2 3 4 5 6 7 8 v
#   X X O X O X X 1
#     X X O X X O 2
#       X X X O X 3
#         X X X O 4
#           X O X 5
#             X X 6
#               X 7

oneof2 @e14 @e16
oneof2 @e25 @e28

oneof2 @e14 @e48
oneof2 @e25 @e57

oneof2 @e37 @e57
oneof2 @e28 @e48

minimize {
	1 : @e14 == yes
	1 : @e16 == yes
	1 : @e25 == yes
	1 : @e28 == yes
	1 : @e37 == yes
	1 : @e48 == yes
	1 : @e57 == yes
}

solve(edges)
print(edges)

# output:
#  @e14 = yes
#  @e16 = no
#  @e25 = no
#  @e28 = yes
#  @e37 = no
#  @e48 = no
#  @e57 = yes
#  energy:  3
```