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

## Design Hash Function 
* Purpose => (Simple Calculation , Low Collision Rate , Less Cluster Phenomenon...)

### Division 
* Concept : "Key(x)" divided by "Bucket Numbers(b)" and get its remainder as an address and save it to hash table
* f(x) = x % b
* Warning -> You have to pick the suitable buckets number 
 * If most of the key value is bucket # 's factor or multiple -> cluster will happen 
 * The Suggestion is , the bucket number is Prime number that > 20

### Mid-Square
* Calculate key's square number and depend on the hash table size select some of the digit as an address
* e.g. 1234^2 = 1522756 , than if hash table is 1000 , we can pick 275 as address number ....

### Folding (1. Shift Folding 2.Folding at the boundaries)
* [1] Shift Folding 
 * x -> x1 , x2 , x3 , x4 .... xn 
 * the length of x1 . x2 ..... (no xn) are the same
 * neglect xn
 * summarize the others and set this value as address 
* [2] Folding at the boundaries
 * x -> x1 , x2 , x3 , x4 .... xn 
 * the length of x1 . x2 ..... (no xn) are the same
 * select the all of the even number -> and flip it (123 -> 321) 
 * summarize x1 , x2 ....xn , as address

### Digit Analysis
* suitable for , large number's static files (previous assumption , you know all the key value)
* look up each key's digit , if it's not distribution , delete that specific digit ...

## Collision Handling
* Open Addressing -> (utilize the empty space in the hash table , previous assumption hash table size b > data # n)
 * Linear Probing
 * Quadratic Probing
 * Rehashing
* Chaining -> (get more linked list since collision)

### Linear Probing
* Since collision look for another slot on the same bucket , if overflow look for the space in next bucket ,.... keep going , if there you come back to starting pt (means all the hash table is full)
* Probing Method : (f(x)+ i) % b 
 * f(x) : hash function
 * i : collision numbers
 * b : hash table size 
* Suitable for "Not Full" Hash Table
* If it is near to full , enlarge the hash table
* Cons : it may coz collision occcur again and again (cluster....)

### Quadratic Probing
* We apply this method to acc jump out of the cluster area 
* (f(x)+-i^2) % b

### Rehashing
* f1(x) -> if collision -> f2(x) ...  

? How about delete combine to collision problem ???

### Chaining

