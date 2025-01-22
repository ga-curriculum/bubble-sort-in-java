<h1>
  <span class="headline">Bubble Sort in Java</span>
  <span class="subhead">Bubble Sort Implementation</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to code a selection sort algorithm in Java.

## Bubble sort demo
For this demo, lets consider an array of daily temperatures for a week and we need to sort them from the lowest to the highest.

```java
public class BubbleSort {

    // Method to perform Bubble Sort
    public static void bubbleSort(int[] temperatures) {
        int n = temperatures.length;

        for (int i = 0; i < n - 1; i++) {
            // To optimize, track whether any swaps were made
            boolean swapped = false;

            for (int j = 0; j < n - i - 1; j++) {
                if (temperatures[j] > temperatures[j + 1]) {
                    // Swap adjacent elements if they are in the wrong order
                    int temp = temperatures[j];
                    temperatures[j] = temperatures[j + 1];
                    temperatures[j + 1] = temp;
                    swapped = true;
                }
            }

            // If no swaps were made, the array is already sorted
            if (!swapped) {
                break;
            }
        }
    }

    // Main method to demonstrate Bubble Sort
    public static void main(String[] args) {
        int[] weeklyTemperatures = {30, 25, 28, 35, 32, 31, 27};

        System.out.println("Original Temperatures:");
        for (int temp : weeklyTemperatures) {
            System.out.print(temp + " ");
        }

        // Sort temperatures using Bubble Sort
        bubbleSort(weeklyTemperatures);

        System.out.println("\n\nSorted Temperatures:");
        for (int temp : weeklyTemperatures) {
            System.out.print(temp + " ");
        }
    }
}
```

## Independent practice
Write a Java program to sort the heights of students in a class using Bubble Sort.

- **Input**: Array of student heights in centimeters.
- **Output**: Sorted heights in ascending order.