# practical_1

# Summary:-
In this experiment, five sorting algorithms were implemented and analyzed: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, and Quick Sort. Each algorithm takes a list of numbers as input, sorts the elements in ascending order, and measures the execution time. Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order. It is simple but inefficient for large datasets. Selection Sort finds the smallest element from the unsorted portion and places it in the correct position. Its performance remains O(n²) in all cases. Insertion Sort inserts each element into its proper position within the sorted portion of the array. It performs well for small or nearly sorted datasets. Merge Sort follows the divide-and-conquer approach by splitting the array into smaller parts, sorting them, and then merging them. It provides consistent O(n log n) performance. Quick Sort selects a pivot element and partitions the array into smaller and larger elements before recursively sorting them. It is generally one of the fastest sorting algorithms in practice. The execution time and complexity analysis help compare the efficiency of these sorting techniques for different input sizes.

# Conclusion:-
From the analysis, it is observed that Bubble Sort, Selection Sort, and Insertion Sort are suitable for small datasets but become inefficient as the number of elements increases because of their O(n²) time complexity. Merge Sort and Quick Sort perform much better for large datasets with an average time complexity of O(n log n). Among all the algorithms, Quick Sort is generally the fastest in practical applications, while Merge Sort provides stable and predictable performance. Therefore, for large amounts of data Merge Sort and Quick Sort are preferred, whereas Insertion Sort can be useful for small or nearly sorted datasets. The experiment demonstrates the importance of choosing the appropriate sorting algorithm based on the size and nature of the data.

# practical_2

# Summary
The binary_search() function repeatedly divides the search range into two halves. It compares the target value with the middle element and eliminates the half of the list where the target cannot exist. This process continues until the target is found or the search range becomes empty. The program also uses time.perf_counter() to measure and display the execution time of the binary search operation. If the target is found, its index in the sorted list is displayed; otherwise, the program reports that the target was not found. Time Complexity: Best Case: O(1) Average Case: O(log n) Worst Case: O(log n) Space Complexity: O(1)

# Conclusion
Binary Search is an efficient searching algorithm, especially for large sorted datasets. By eliminating half of the remaining elements after each comparison, it significantly reduces the number of operations required compared with a linear search. The program demonstrates that Binary Search has a worst-case time complexity of O(log n) and uses constant extra space, making it highly efficient. However, the list must be sorted before searching. Therefore, Binary Search is most beneficial when the data is already sorted or when the same sorted data will be searched multiple times.

# practical_3
# Summary
In the Max-Heap Sort implementation, the elements are converted to negative values because Python's heapq provides a Min Heap by default. The elements are then repeatedly removed from the heap and converted back to positive values, producing the array in descending order. For example, [1, 5, 3] produces [5, 3, 1]. In the Min-Heap Sort implementation, the input list is directly converted into a Min Heap using heapq.heapify(). The smallest element is repeatedly removed from the heap, producing the array in ascending order. For example, [18, 7, 45] produces [7, 18, 45]. Both implementations have: Best Case: O(n log n) Average Case: O(n log n) Worst Case: O(n log n) The programs also calculate the actual execution time for the sorting operation.

# Conclusion
Heap Sort is an efficient sorting technique that provides a consistent O(n log n) time complexity in the best, average, and worst cases. The Min Heap can be used to sort elements in ascending order, while the Max Heap can be used to sort elements in descending order. The programs demonstrate how heaps can be effectively used for sorting and how Python's heapq module simplifies heap operations. Compared with simpler sorting algorithms such as Bubble Sort and Selection Sort, Heap Sort is generally more suitable for larger datasets because its performance remains O(n log n) even in the worst case.

# practical_4
# summary
In the Iterative method, a for loop multiplies all integers from 1 to n to calculate the factorial. In the Recursive method, the function repeatedly calls itself with n-1 until it reaches the base case of 0 or 1. For example, when the input is 5, both methods produce the result 120. The time complexity of both methods is O(n) because they perform approximately n multiplication operations. Iterative Time Complexity: O(n) Recursive Time Complexity: O(n) Iterative Space Complexity: O(1) Recursive Space Complexity: O(n), due to the function call stack The program also compares the execution times of the two approaches.

# Conclusion
Both iterative and recursive methods successfully calculate the factorial of a number and have O(n) time complexity. The iterative approach generally uses less memory because it does not require recursive function calls, giving it an advantage for very large values of n. The recursive approach is simpler and demonstrates the concept of recursion, but it requires additional stack memory and may encounter Python's recursion-depth limitation for sufficiently large inputs. Therefore, the iterative method is generally more memory-efficient, while the recursive method is useful for understanding and demonstrating recursive problem-solving.

# practical_7
# Summary
The Making Change Problem is solved using Dynamic Programming by breaking the problem into smaller subproblems. An array is used to store the minimum number of coins required for each amount. Previously calculated results are reused, which makes the algorithm more efficient than repeatedly solving the same subproblems.

# Conclusion
The Making Change Problem demonstrates the importance of Dynamic Programming in solving optimization problems. The algorithm successfully finds the minimum number of coins needed to make a given amount. It provides an efficient solution with a time complexity of O(amount × number of coins) and can be applied to various real-world problems involving resource allocation and optimization.

# Practical_5
# Summary
The 0/1 Knapsack Problem is solved efficiently using Dynamic Programming by dividing the problem into smaller subproblems. A two-dimensional DP table is used to store the maximum value possible for different numbers of items and capacities. For every item, the algorithm decides whether including or excluding it gives a better result.

# Conclusion
The implementation of the 0/1 Knapsack Problem using Dynamic Programming successfully finds the maximum possible value without exceeding the knapsack's capacity. Dynamic Programming avoids repeated calculations and provides an efficient solution compared with a simple recursive approach. This method is useful in resource allocation, budget planning, cargo loading, and other optimization problems.

# Practical_6
# Summary
Matrix Chain Multiplication is an optimization problem where the objective is to determine the best order for multiplying a sequence of matrices. Dynamic Programming is used to store the minimum multiplication cost of smaller, matrix chains and reuse those results to solve larger chains efficiently.

# Conclusion
The Matrix Chain Multiplication problem using Dynamic Programming successfully. finds the minimum number of scalar multiplications required to multiply a sequence of matrices. By solving smaller subproblems and storing their results in a DP table, The algorithm avoids repeated calculations and provides an efficient solution with O(n³) time complexity.
# pract-DAA-8
Summary

The program implements graph traversal using Depth First Search (DFS) and Breadth First Search (BFS). DFS explores a graph deeply before backtracking, while BFS explores the graph level by level. DFS uses recursion or a stack, whereas BFS uses a queue.

Conclusion

DFS and BFS are efficient graph-searching techniques. DFS is useful for deep exploration and path-related problems, while BFS is useful for level-wise traversal and finding the shortest path in an unweighted graph. Both algorithms have a time complexity of O(V + E).

# pract-DAA-9
Summary

Prim’s algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a weighted, connected, undirected graph. It starts with one vertex and repeatedly selects the minimum-weight edge that connects a selected vertex to an unselected vertex.

Conclusion

Prim’s algorithm efficiently constructs a Minimum Spanning Tree by adding the minimum-cost edge at each step without creating unnecessary connections. For the given graph, the MST has a minimum cost of 13. The implementation using an adjacency matrix has a time complexity of O(V²).

# pract-DAA-10
Summary

Kruskal’s algorithm is a greedy algorithm used to find the Minimum Spanning Tree. It first sorts all edges according to their weights and then selects the smallest edges one by one while avoiding cycles. The Union-Find technique is used to detect cycles.

Conclusion

Kruskal’s algorithm provides an efficient way to construct a Minimum Spanning Tree by selecting the lowest-weight edges without forming cycles. For the given graph, the MST has a minimum cost of 13. Its time complexity is O(E log E) because the edges must be sorted.
