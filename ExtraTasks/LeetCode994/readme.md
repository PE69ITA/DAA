## 1. Problem Summary

The goal is to find the minimum number of minutes required for all fresh oranges to become rotten.

The grid contains three types of cells:

- `0` - Empty cell.
- `1` - Fresh orange.
- `2` - Rotten orange.

Every minute, a rotten orange makes its adjacent fresh oranges rotten. Only horizontal and vertical neighbors are considered.

If some fresh oranges can never become rotten, the algorithm returns `-1`.

## 2. Graph Model

The grid can be represented as an implicit graph:

- **Vertices:** Cells containing oranges.
- **Edges:** Connections between horizontally or vertically adjacent cells.
- **Starting vertices:** All initially rotten oranges.

The graph is implicit because we do not create a separate adjacency list. Instead, we calculate the four possible neighboring coordinates directly.

We use Multi-Source BFS because the infection starts simultaneously from all initially rotten oranges.

## 3. Chosen Algorithm: Multi-Source BFS

I used Breadth-First Search (BFS) with multiple starting points.

The algorithm uses two sets:

- `rotting` - Coordinates of rotten oranges that form the current BFS frontier.
- `fresh` - Coordinates of all remaining fresh oranges.

The variable `timer` stores the number of minutes passed.

### Algorithm steps

1. Get the number of rows and columns.
2. Find all initially rotten oranges and store their coordinates in `rotting`.
3. Find all fresh oranges and store their coordinates in `fresh`.
4. While fresh oranges remain:
   - If there are no rotten oranges in the current frontier, return `-1`.
   - Check all four neighbors of every coordinate in the current frontier.
   - Collect fresh neighbors into the next frontier.
   - Remove newly rotten oranges from `fresh`.
   - Increase the timer by one.
5. Return the timer when no fresh oranges remain.

## 4. Step-by-Step Worked Trace

Consider the following grid:

```text
2 1 1 0
0 1 1 0
0 0 1 1
```

The initial rotten orange is at coordinate `(0, 0)`.

**Initial state - Minute 0**

```text
2 1 1 0
0 1 1 0
0 0 1 1
```

Current frontier:

```text
rotting = {(0, 0)}
```

Fresh oranges:

```text
fresh = {(0,1), (0,2), (1,1), (1,2), (2,2), (2,3)}
```

**Minute 1**

The orange at `(0, 0)` infects `(0, 1)`.

```text
2 2 1 0
0 1 1 0
0 0 1 1
```

Next frontier:

```text
{(0, 1)}
```

**Minute 2**

The orange at `(0, 1)` infects `(0, 2)` and `(1, 1)`.

```text
2 2 2 0
0 2 1 0
0 0 1 1
```

Next frontier:

```text
{(0, 2), (1, 1)}
```

**Minute 3**

The orange at `(0, 2)` infects `(1, 2)`.

```text
2 2 2 0
0 2 2 0
0 0 1 1
```

Next frontier:

```text
{(1, 2)}
```

**Minute 4**

The orange at `(1, 2)` infects `(2, 2)`.

```text
2 2 2 0
0 2 2 0
0 0 2 1
```

Next frontier:

```text
{(2, 2)}
```

**Minute 5**

The orange at `(2, 2)` infects `(2, 3)`.

```text
2 2 2 0
0 2 2 0
0 0 2 2
```

There are no fresh oranges left.

**Final result: 5 minutes.**

## 5. Correctness Explanation

The algorithm works because BFS processes the infection in levels.

All initially rotten oranges are placed in the first frontier. Each iteration discovers the fresh oranges that can become rotten in the next minute.

The algorithm processes all oranges in the current frontier before moving to the next level. Therefore, every iteration represents exactly one minute.

BFS finds the shortest distance from any initial rotten orange to each reachable fresh orange. This means that every fresh orange becomes rotten at the earliest possible minute.

If fresh oranges remain but the current frontier is empty, no remaining fresh orange can be reached. In this case, the algorithm correctly returns `-1`.

## 6. Time and Space Complexity

Let:

- `m` - Number of rows.
- `n` - Number of columns.

**Time Complexity: O(m × n)**

The algorithm scans the grid to find rotten and fresh oranges. During BFS, each orange can enter the frontier at most once, and each processed orange checks four neighbors.

Therefore, the total time complexity is O(m × n).

**Space Complexity: O(m × n)**

The `rotting` and `fresh` sets can store coordinates for up to all cells in the grid.

Therefore, the auxiliary space complexity is O(m × n).

## 7. Edge Cases and Tests

| Test case | Expected result | Explanation |
|---|---:|---|
| `[[0, 2]]` | `0` | No fresh oranges |
| `[[1, 2]]` | `1` | One fresh orange becomes rotten |
| `[[2, 1, 1]]` | `2` | Infection spreads across the row |
| `[[2, 1, 1], [0, 1, 1]]` | `-1` | Some fresh oranges cannot be reached |
| `[[2, 1, 1, 0], [0, 1, 1, 0], [0, 0, 1, 1]]` | `5` | Infection spreads over five minutes |
| `[[2, 1, 2]]` | `1` | Multiple initial rotten oranges |

## 8. LeetCode Evidence and Video

**LeetCode Submission:**  
[Add your Accepted submission link or screenshot here]

**Screen Recording:**  
[Add your 3–5 minute video link here]

The video demonstrates the graph interpretation, Multi-Source BFS, the minute-by-minute trace, the source code, and the complexity analysis.

---

**Implementation Note**

This implementation uses sets to represent BFS levels instead of a traditional queue. The current `rotting` set represents the oranges that spread the infection during the current minute, while the newly discovered oranges form the next frontier.
