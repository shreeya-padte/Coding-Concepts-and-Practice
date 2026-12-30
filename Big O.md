# **Big O Notation & Algorithm Complexity**

A reference guide and code repository demonstrating time and space complexity across common algorithms and data structures.

## **Complexity Cheat Sheet**

| Notation | Name | Growth Rate | Common Example |
| :--- | :--- | :--- | :--- |
| **O(1)** | Constant | Stays flat regardless of input size | Array index lookup, hash table insert |
| **O(log n)** | Logarithmic | Cuts the problem size in half each step | Binary search on a sorted array |
| **O(n)** | Linear | Grows directly in proportion to input | Single pass through an unsorted list |
| **O(n log n)** | Linearithmic | Divides input and processes each part | Merge sort, heap sort, quick sort (avg) |
| **O(n^2)** | Quadratic | Nested iterations over the input | Bubble sort, insertion sort, selection sort |
| **O(2^n)** | Exponential | Doubles with each additional element | Naive recursive Fibonacci, subset generation |
| **O(n!)** | Factorial | Grows by all possible permutations | Brute-force Traveling Salesperson |

---

<img width="627" height="373" alt="Screenshot 2026-12-30 at 12 57 25 PM" src="https://github.com/user-attachments/assets/ac508372-0400-408c-aa30-609a71705fbf" />

*Adapted from Tarry Singh, ["The Big O notation and its significance in LLMs,"](https://linkedin.com) LinkedIn (Dec 20, 2024).*



## **Code Examples (C++)**

### **O(1) — Constant Time**

Execution time does not change with the size of `arr`.

```cpp
int getFirstElement(const std::vector<int>& arr) {
    return arr[0];
}
```

### **O(log n) — Logarithmic Time**

The search space is halved on every iteration.

```cpp
int binarySearch(const std::vector<int>& arr, int target) {
    int left = 0, right = static_cast<int>(arr.size()) - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

### **O(n) — Linear Time**

Visits every element once in the worst case.

```cpp
int findMax(const std::vector<int>& arr) {
    int maxVal = arr[0];
    for (int num : arr) {
        if (num > maxVal) maxVal = num;
    }
    return maxVal;
}
```

### **O(n^2) — Quadratic Time**

Nested loops compare every pair of elements.

```cpp
void printAllPairs(const std::vector<int>& arr) {
    for (size_t i = 0; i < arr.size(); ++i) {
        for (size_t j = 0; j < arr.size(); ++j) {
            std::cout << arr[i] << ", " << arr[j] << "\n";
        }
    }
}
```
