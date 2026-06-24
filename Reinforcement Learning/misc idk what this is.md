
in *RRT-star*  generates n random samples, each sample needs nearest neighbour search(uses KD-tree study this) and edge rewiring both take O(logn) per sample time because it requires updating priority queue
so O(nlogn)
and stores n nodes at each time = O(n)

in *A-star* also priority queue used(stores nodes sorted by f(n) value)
and hash map (study this) for costs (g(n)) that takes o(1)
hash map for parent pointers as well


operations are =
insert node = O(logn)
extract best node = O(logn)
Update cost based on new founding = O(logn)
check neighbour = O(1)
path reconstruction = O(n)

best case, no updating etc = O(n)
worst case explores all nodes like dijkastra = 

