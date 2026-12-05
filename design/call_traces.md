contains([7,12,3], 3)
|
v
contains([12,3], 3)
|
v
contains([3], 3)
returns true

true flows back
true flows back
true flows back

all_distinct([1, 2, 3])
contains([2, 3], 1) -> false
|
v
all_distinct([2, 3])
contains([3], 2) -> false
|
v
all_distinct([3])
returns true

true returns to all_distinct([2, 3])
true returns to all_distinct([1, 2, 3])

Number of all_distinct calls: 3
