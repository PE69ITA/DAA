## 1. Problem Summary

The task is to count the number of islands in a 2D grid.

Each cell contains:
- `"1"` – land.
- `"0"` – water.

An island is formed by connected land cells. Cells can connect horizontally or vertically. Diagonal connections are not allowed.

The goal is to return the total number of separate islands.

## 2. Graph Model

The grid can be represented as an implicit graph.

- **Vertices:** Each land cell (`"1"`) represents a vertex.
- **Edges:** An edge exists between two land cells if they are adjacent horizontally or vertically.
- **Connected Components:** Each island represents one connected component of the graph.

We do not need to construct an adjacency list. Instead, we check the four neighboring cells directly.

The four possible directions are:
- Down: `(i + 1, j)`
- Up: `(i - 1, j)`
- Right: `(i, j + 1)`
- Left: `(i, j - 1)`

Diagonal neighbors are not considered.

## 3. Chosen Algorithm: DFS

I used Depth-First Search (DFS) to explore each island.

The algorithm works as follows:

1. Iterate through every cell in the grid.
2. If a cell contains `"1"`, a new island has been found.
3. Increase the island counter.
4. Start DFS from that cell.
5. Mark the current cell as visited by changing `"1"` to `"0"`.
6. Recursively explore all four neighboring directions.
7. Continue until all connected land cells have been visited.
8. Return the total island count.

Instead of using a separate visited array, the algorithm modifies the original grid.

## 4. Worked Example and Trace

Consider the following grid:

```text
1  1  0  0  1
1  0  0  0  1
0  0  1  0  0
```

There are three separate islands.

**Step 1: Start the first DFS**

The first land cell is found at `(0,0)`.

DFS visits the connected cells:

```text
V  V  0  0  1
V  0  0  0  1
0  0  1  0  0
```

`V` means visited.

Counter = 1.

**Step 2: Find the second island**

The next unvisited land cell is at `(0,4)`.

DFS visits:

```text
V  V  0  0  V
V  0  0  0  V
0  0  1  0  0
```

Counter = 2.

**Step 3: Find the third island**

The next unvisited land cell is at `(2,2)`.

It has no connected land neighbors.

```text
V  V  0  0  V
V  0  0  0  V
0  0  V  0  0
```

Counter = 3.

**Final Result:**

```text
Output: 3
```

## 5. Correctness Explanation

The algorithm counts every island exactly once.

When the algorithm finds an unvisited land cell, it increases the counter and starts DFS.

DFS visits every land cell connected to the starting cell through horizontal or vertical movements.

Each visited cell is changed from `"1"` to `"0"`. Therefore, it cannot be visited again during the outer grid traversal.

As a result:
- Every island is counted when its first cell is discovered.
- All cells belonging to that island are marked as visited.
- No island is counted more than once.
- Water cells are ignored.

Therefore, the algorithm correctly returns the number of islands.

## 6. Time and Space Complexity

Let:
- `m` = number of rows.
- `n` = number of columns.

**Time Complexity: O(m × n)**

The algorithm iterates through every cell once.

Each land cell is visited by DFS only once because it is marked as water after being visited.

Therefore, the total time complexity is O(m × n).

**Auxiliary Space Complexity: O(m × n)**

In the worst case, the entire grid consists of one large island.

The recursive DFS can create a call stack containing up to O(m × n) calls.

The algorithm does not create a separate visited array.

## 7. Edge Cases and Tests

| Test Case | Expected Output |
|---|---:|
| Empty grid | 0 |
| All water | 0 |
| One land cell | 1 |
| One large connected island | 1 |
| Multiple separate islands | 3 |
| Diagonal land cells only | 2 |

## 8. LeetCode Evidence and Video

**LeetCode Accepted:** [Insert Accepted submission link or screenshot]

**Screen-sharing video:** [Insert video link]

The video demonstrates:
- The graph representation.
- The DFS algorithm.
- The traversal of an example grid.
- The correctness of the solution.
- Time and space complexity.

