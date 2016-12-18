# What is sorting ?
* The purpose of sorting -> (1. searching  2. matching)
 * Selection Sort
 * Insertion Sort
 * Bubble Sort
 * Shell Sort
 * Quick Sort
 * Merge Sort
 * Radix Sort
 * Binary Tree Sort
 * Heap Sort 

# Sorting Classification
* according to store position 
 * Internal Sorting -> All in memory
 * External Sorting
* according the changes of the same data, the order before and after sorting
 * Stable Sorting 
 * Unstable Sorting
* according to sorting efficiency 
 * easy sort O(n^2) -> selection , insertion , bubble sort 
 * high order sort O(nlog2n) -> merge , heap sort   

# Selection Sort
* Pick the smallest number in the left data set 
* Record how many times that you are already sort.
* n data , you'll have n-1 round 
* Its unstable sort

# Insertion Sort
* similar to poker games , when someone is dealing the card , you can sort at the same time .
* Its stable sort
* time complexity
 * Best Case O(n)
 * Worst Case O(n^2)
 * Average Case O(n^2)
* space complexity
 * O(1) -> need one extra space to record how many data that we've already insert. (var next)

# Bubble Sort
* n data , n-1 round 
* every round switch the max number in the list to the right 
* record how many number that have been sorted 
* Its stable sort
* time complexity -> (in best , worst , avg) = O(n^2)
* space complexity -> O(1) -> one extra space to save (temp)

# Shell Sort
* Staggered the whole array according to previous set interval length.
* divide into numerous(d) small array.
* Sorted it by insertion sort individually . till d = 1 
* compare to pure insertion sort , shell -> (decrease the times that you move data , enhance sorting performance)
* time complexity -> O(nlog2n) ~ O(n^2) -> depend on d 
* space complexity -> O(1)-> temp()
* Its unstable sort
* Shell is easy to implement and its suitable even if the amount of data is large 
 d suggestions (from Kunth) -> 1 , 4 , 13 , 40 , ...  

# Quick Sort 
* pick a "pivot" from current data 
* switch pivot -> finally the number in the left hand side 

# Merge Sort

# Radix Sort

### 基數排序 (Radix Sort) => Imagine it as Poker card , is much easier to think of  => 先比大小再比花色 (Compare to number first then Color )

### Radix Sort belongs to "Distribution Sort" 

* MSD (Most Significant Digit First) => High to Low (e.g. Hundreds -> Tens -> Digits)
* LSD (Least Significant Digit First) => Low to High

### How to implement it ?
* R * N Array

### Radix Sort (aka Bucket Sort)

### Radix Sort is "Stable Sort" => The input sequential is the same as the output if the number are the same.

### Time Complexity of Radix Sort ? => O(nlogm) , n is the data numbers , r is the radix , max data amount is m
### Space Complexity if Radix Sort ? => Need Extra Space to store the bucket's data. You can also modify it by using linked-list instead of array.
 
# Binary Tree Sort 

# Heap Sort  

