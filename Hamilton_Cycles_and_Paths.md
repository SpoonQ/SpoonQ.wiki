```
const vertices := [@v1, @v2, @v3, @v4, @v5, @v6, @v7, @v8 ]
type order 1..len(vertices)
order vertices
different(vertices)

pragma strengthConstant 100

define nopath @a @b := !(@a -> @b), !(@a == len(vertices), @b == 1)

# O : (u, v) in E, X : otherwise
#         u
# 1 2 3 4 5 6 7 8  
#   O O O X O X X 1
# X   X X O X X O 2
# X O   O X X O X 3
# O X O   O X X O 4 v
# X X O O   X O X 5
# X O X X O   X X 6
# O X O X X O   O 7
# O O X O X X O   8

nopath @v1 @v2
nopath @v1 @v3
nopath @v1 @v5
nopath @v1 @v6
nopath @v2 @v4
nopath @v2 @v5
nopath @v2 @v7
nopath @v3 @v2
nopath @v3 @v6
nopath @v3 @v8
nopath @v4 @v2
nopath @v4 @v6
nopath @v4 @v7
nopath @v5 @v1
nopath @v5 @v3
nopath @v5 @v7
nopath @v5 @v8
nopath @v6 @v2
nopath @v6 @v3
nopath @v6 @v4
nopath @v6 @v5
nopath @v6 @v8
nopath @v7 @v1
nopath @v7 @v2
nopath @v7 @v4
nopath @v7 @v6
nopath @v8 @v1
nopath @v8 @v3
nopath @v8 @v5
nopath @v8 @v6

solve(vertices)
print(vertices)

# output:
#  @v1 = 2
#  @v2 = 5
#  @v3 = 6
#  @v4 = 7
#  @v5 = 8
#  @v6 = 1
#  @v7 = 3
#  @v8 = 4
```