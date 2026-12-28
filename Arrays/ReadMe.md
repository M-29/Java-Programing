## Length Of Longest Substring
In this question we have taken a two pointer approach in which we have taken a character set and we are adding elements until we found duplicate once we found duplicate we will start removing elements from left until we are able to remove element present at right position. once it got deleted we will add element at right and calculate the max.

## Longest SubArray Of 1's After Deleting One Element
In this question we have used sliding window concept in which we are running the loop till length of the array in which we are incrementing the zeroleft pointer if zero found and running the loop if zeroleft is greater than 1 we are decremnting the zero left pointer if start pointer value is zero and increasing the start pointer and calculating the maximum lenght of subarray.

## Two Sum
In this question we have used hashmap approach in which we have taken a difference of target element with every element in the array 
**Case1** if we did not found the complement in hashmap we are storing the element at that position as key and its index as a value in the hashmap. 
**Case2** if we found the complement in hashmap we are returning the value of complement from the hashmap and index of current element.

## Pivot Index
In this question we find the sum of array and traverse loop again and chaeck by substracting every element ans left most elements sum is equal to the right most elements sum else return -1.

## Highest Altitude
In this question we will take array of size n+1 and at 0th position will store zero and traverse the loop and add every element of given array to the new array and calculate the max and return the highest altitude.

## Majority Element
In this question we will solve using Moore's algorithm in which we count the vote and increment only compare with previous element is equal to current element.

## Greatest Common Divisor
To find GCD of number we use **Euclidean Algorithm** where GCD of two numbers doesn’t change if we replace the bigger number with the remainder of both numbers.
gcd(a, b) = gcd(b, a % b)
👉 Repeat until b = 0
👉 Final answer = a

## Kids With The Greatest Number Of Candies
In this question we will find the maximum candy and then compare max candy with each candy and return the array.

## Product Of Array And Self 
In this question we will find the prefix and suffix of each array element and then multiply with each other.

## Increasing Triplet Subsequence
In this question we just need to track two smallest values:
first → smallest so far
second → second smallest so far

## Missing Number
In this question we are using cyclic sort approach that:
1. Every number should be at its correct index
2. For range 0 to n, correct index = value itself
3. Ignore number n (because index n doesn't exist)
4. After sorting, the index where value ≠ index → missing number

## Find All Numbers Disappeared in an Array
In this question we are using Cyclic Sort Concept that :
1. Correct index for a number = value - 1
2. Place every number at its correct index
3. After that, check:
    If arr[i] != i + 1 → number (i + 1) is missing

## Count number of students
Instead of simulating the queue (which is messy and slow), you:
    Count how many students prefer:
        0 → circular sandwich
        1 → square sandwich
    Then iterate over sandwiches and try to serve them
    
    int[] arr = {0,0};
    arr[0] → number of students who want circular
    arr[1] → number of students who want square
    
    for(int std : students){
    arr[std]++;
    Count preferences

## Merge Sorted Array
In this question we can solve question with two approaches\
    **Approach 1**  we will first find the correct insertion position for the element of nums2 and shift the element to right and insert the element at that position but the time complexity is O(mn + n^2)\
    **Approach 2** we will use three pointer and compare value of nums1 and nums2 the greater one will shift at the end of the array the time complexity for this approach is O(m+n)
    
## Remove Elements from array
In this question we can solve with two approaches\
    **Approach 1** we will traverse the array and if we found the match we will shift elements to the right\
    **Approach 2** we will use two pointer and traverse the array and shift only those element which are not equal to the match value\ 

## H-Index
H-Index is a metric used to measure the research productivity and impact of a researcher based on their published research papers and the number of citation those paper receive.\
**Citation :-** A citation means giving credit to someone else's work or research when you use their information in your own work.\
Imagine:\
1. A researcher named Rahul writes a research paper about Artificial Intelligence.
2. Another researcher named Amit reads Rahul's paper.
3. Amit writes his own research paper and uses some information or findings from Rahul's paper.
4. Amit mentions Rahul's paper as a reference in his research.\
This is called a citation.
