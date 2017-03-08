#**Bubble Sort**
###4.3.5.1
 
* The bubble sort is a simple way to sort an unordered list of items. It is also unfortunately extremely inefficient.
* It checks two adjacent items in a list from left to right, swapping the items if they are reverse order and not doing anything if they are in order.
* It then moves on to the next pair until it finishes the line.
* The code will check if 0 swaps have been made (i.e. the list is in order) and if this is not the case, it will redo the process above.
* After each run-through of the sort, the top item will be ordered so the sort will be ran one less time.
 
*Here is a picture example of one pass-through of the bubble sort.*
![](http://3.bp.blogspot.com/-4pjJv__PsD4/T_bNfSTCX5I/AAAAAAAAACM/YkllANR1lrI/s1600/BubbleSortInteration.jpg)
 
* The time complexity of a bubble sort is O(n^2) (n squared) in Big O notation.

An example of pseudo code for the bubble sort is:

`FOR i = 1 TO NUMBEROFITEMS

    FOR j = 1 TO NUMBEROFITEMS

        IF ELEMENT1 > ELEMENT2

           SWAP ELEMENT1 AND ELEMENT2

        END IF

    END FOR

 `END FOR`

