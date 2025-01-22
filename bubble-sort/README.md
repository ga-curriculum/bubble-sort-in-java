<h1>
  <span class="headline">Bubble Sort in Java</span>
  <span class="subhead">Bubble Sort</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to explain a bubble sort algorithm.

## Introduction to bubble sort
Bubble Sort is a simple comparison-based sorting algorithm. It works by repeatedly stepping through the array, comparing adjacent elements, and swapping them if they are in the wrong order. Each run through the list, from start to finish, is known as a pass. The bubble sort continues until a pass is made where no values have been swapped. At this point, the list is sorted.

![Pictorial representation of a bubble sort algorithm on a sequence of five numbers](./assets/BubbleSort.png)

### Characteristics of bubble sort
- **Comparison-based**: It compares adjacent elements repeatedly.
- **In-place**: It does not require extra memory. Sorting is done within the array.
- **Stable**: It preserves the relative order of duplicate elements as it was in the original array.
- **Iterative**: It involves iterative comparisons nested inside iterative passes through the array.

## Pseudocode for bubble sort
```plaintext
FUNTION BubbleSort(array):
    SET n = length of array
    FOR i FROM 0 TO n-1:
        FOR j FROM 0 TO n-i-1:
            IF array[j] > array[j+1]:
                EXECUTE SWAP(array[j], array[j+1])
```

## Time complexity of bubble sort
Considering each comparison in the sorting process takes a constant time C, the total time complexity can be analyzed by summing up the comparisons required for each pass. In Bubble Sort, the first pass requires n-1 comparisons, the second pass requires n-2 comparisons, and so forth, down to just 1 comparison in the last pass. This sequence of comparisons can be expressed as:
```plaintext
C × (n-1 + n-2 + … + 2 + 1)
```
This arithmetic series sums up to n(n-1)/2, which simplifies to O(n^2) time complexity. This quadratic time complexity indicates that bubble sort becomes inefficient as the size of the array increases, particularly for large datasets.

## Space complexity of bubble sort
Bubble Sort is an in-place sorting algorithm. This means it does not require any additional storage as it rearranges the numbers within the original array itself. Consequently, the space complexity of Bubble Sort is O(1), signifying that it requires a constant amount of additional memory regardless of the array size.

## Advantages of bubble sort
- **Simplicity**: It is easy to understand and implement.
- **Stability**: It preserves the relative order of duplicate elements as it was in the original array.
- **Memory efficient**: As an in-place sorting algorithm, bubble sort does not require additional memory allocation, which makes it memory efficient.
- **Efficient on small datasets**: It performs well with smaller arrays where the lesser number of elements makes its simplicity advantageous.

## Drawbacks of bubble sort
- **Inefficient on large datasets**: Due to its O(n^2) time complexity, the performance of bubble sort deteriorates rapidly as the size of the data set increases. This exponential growth in time makes it unsuitable for practical use in large-scale applications.
- **Unnecessary comparisons**: Even if the array is sorted, the algorithm continues until it completes its iterations. This makes the algorithm slow overall.

## Final reflections
Bubble Sort is one of the simplest sorting algorithms but is generally inefficient for larger datasets. However, it is useful for teaching and understanding fundamental sorting principles. It is best used in situations where data sets are small, or memory conservation is critical, and where ease of implementation outweighs the need for speed.
