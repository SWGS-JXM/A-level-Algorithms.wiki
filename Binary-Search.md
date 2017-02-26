##Binary Search
#####4.3.4.2

Click [here](https://www.programming-algorithms.net/image/id/40163) for image.

Binary searching is a more efficient searching method that linear searching. It works by comparing the number in the middle of a list to the number you are searching for. If this is not the number required because it is too high, the algorithm will then compare the number 1/4 of the way through the list with the required number. If it is too low it will compare the required number with the number 3/4 of the way through the list. This is repeated, halving the number of remaining possible matching numbers each time until eventually the number being compared with the required number matches it.

The time complexity of a binary search is O(log(n)).