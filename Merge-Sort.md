# Merge Sort
The merge sort algorithm is a recursive algorithm that splits an array into halves until each subarray has one element; it then sorts those arrays and then merges them back into one array. 

This implementation uses generics

# Methods
### (public) (void) Sort(T[] Array)
Implements IComparable\<T> interface to use in comparison of elements. Then calls the Sort method that takes a comparer as a parameter

### (public) (void) Sort(T[] Array, IComparer\<T> comparer) 
This takes in an array to sort and the comparer object to pass into the actual sorting method for comparison of elements while only needing one method to use the IComparable\<T> interface. This method also creates a buffer array, which is a new array of the same length to pass into the sorting method. This buffer array is used to bypass creating two different subarrays in the merge method.

### (private) (void) Sorter(T[] Array, T[] Buffer, int left, int middle, int right, IComparer\<T> comparer)
This is the recursive method that calls itself until each subarray is 1 element. It gets the middle of the array and calls itself twice, first call is the left half and the second call is the right half. It will now sort the left and right half and finally merge both halves into one array with the Merge method

### (private) (void) Merge(T[] Array, T[] Buffer, int left, int middle, int right, IComparer\<T> comparer)
This copies the left and right half of the subarrays into the buffer. It will now copy over the smallest element among the current positions of both halves into the main array until one half is exhausted. It will then add the remaining half of the left side (right side is already ordered in place)
