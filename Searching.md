## Linear search

When the items in an array are not in order, finding a particular value needs to be with linear search.  This means, each item needs to be examined one after another until you either find the value you are looking for of determine that the value is not present.  

For example, suppose the array where `a = [3, 9, 2, 11, -2]`.  If we were given a value _k_ to find in _a_, we would compare _k_ with 3, then 9, then 11, then -2.  If _k_ where equal to 9, then the search would stop after the second comparison.  If _k_ were 12, then the search would require 5 comparisons to determine that _k_ is not in _a_.  So in the worst case scenario, if there are _n_ values in the array, then it would take _n_ comparisons to determine that k is not in _a_.  As the size of the array increases, the amount of work needed to locate _k_ in _a_ in the worst case increases proportionately.
