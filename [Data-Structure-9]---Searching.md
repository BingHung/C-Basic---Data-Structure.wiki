# [1] Guideline

## Sequential Search
* Linear Search

## Nonsequential Search 
* Binary Search
* Interpolation Search
* Hashing

# [2] Sequential Search

## Time Complexity
* Best Case => O(1)
* Worst Case => O(n)
* Average Case => (1+n)/2 ~ O(n)

# [3] Binary Search 
* Previous Assumption -> Have Been Sorted Already 

## Compare to Binary Search and Linear Search
* Linear Search is suitable for 
 * not in ordered data 
 * less data # 
 * record often changes situations
* Binary Search is more suitable for 
 * Sorted data
 * More Data #
 * Data Not frequently changed situation (e.g. insert , delete , update ...)

## Time Complexity
* Best Case => O(1)
* Worst Case => O(log2n)
* Average Case => O(log2n)

# [4] Interpolation Search
* Previous Assumption -> Have Been Sorted Already 
* Suitable for
 * Sorted data
 * More Data #
 * Data Not frequently changed situation (e.g. insert , delete , update ...)
 * uniform distribution

## Compare to Binary Search and Interpolation Search
* Binary Search is divided in the middle .
* Interpolation Search is divided depend on key ratio
* If the distribution is much uniform  , Interpolation is better than Binary Search

## Time Complexity
* Best Case => O(1)
* Worst Case => O(n)
* Average Case => O(log2log2n)

# [5] Hash Table
* Previously, No matter Sequential Search , Binary Search , Interpolation Search -> they are based on "Comparison" , that performance depend on the times they've compared.

## Principle of Hash
* Key to Address -> Save data in the relative address (Key -> Hash Function -> Address)
* We put data on relative address on Hash Table !!!
* Search : (Key -> Hash Function -> Address)   

## Time Complexity can be O(1)

## KeyWords
* Hash Function
 * f(key) = address 
 * common f(x) -> division , mid-square , folding , digit analysis
* Hash Table
 * Fixed size and memory continue space
* Bucket 
* Slot 
* Collision
* Overflow
* Synonym
* Cluster
* Loading Density / Loading Factor
* Identifier
* Identifier Density

## Pros of Hash
* No need to sort first
* If no collision or overflow , you just need O(1)
* You can compress data by suitable hash function 
* Security , you must know hash function to look for the data 

## Cons of Hash
* Memory space must bigger than data file space to decrease collision  ???

