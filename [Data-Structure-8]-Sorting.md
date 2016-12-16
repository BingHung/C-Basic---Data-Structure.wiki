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
 
