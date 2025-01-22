<h1>
  <span class="headline">[tktk Headline]</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Solution for independent practice
```java
public class BubbleSortAssignment {

    public static void bubbleSort(int[] heights) {
        int n = heights.length;
        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;

            for (int j = 0; j < n - i - 1; j++) {
                if (heights[j] > heights[j + 1]) {
                    int temp = heights[j];
                    heights[j] = heights[j + 1];
                    heights[j + 1] = temp;
                    swapped = true;
                }
            }

            if (!swapped) break;
        }
    }

    public static void main(String[] args) {
        int[] studentHeights = {160, 170, 150, 155, 165};

        System.out.println("Original Heights:");
        for (int height : studentHeights) {
            System.out.print(height + " ");
        }

        bubbleSort(studentHeights);

        System.out.println("\n\nSorted Heights:");
        for (int height : studentHeights) {
            System.out.print(height + " ");
        }
    }
}
```
