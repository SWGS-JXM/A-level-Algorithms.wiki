##Binary Search
#####4.3.4.2

Binary searching is a more efficient searching method that linear searching. It works by comparing the number in the middle of a list to the number you are searching for. If this is not the number required because it is too high, the algorithm will then compare the number 1/4 of the way through the list with the required number. If it is too low it will compare the required number with the number 3/4 of the way through the list. This is repeated, halving the number of remaining possible matching numbers each time until eventually the number being compared with the required number matches it.

Click [here](https://www.programming-algorithms.net/image/id/40163) for image. The image shows a bubble sort trying to find 6 in a descending list. It first checks the 4th number, which is 4 (too low), so it checks the number halfway between the 1st and 4th number, which could either be number 2 or 3, but it chooses 2. This is 7 which is too high, so the only remaining number between the 2nd and 4th number is checked, which is the number 6, matching the required number.

The time complexity of a binary search is O(log(n)).