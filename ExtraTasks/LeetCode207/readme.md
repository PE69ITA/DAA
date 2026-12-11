## 1. Problem Summary

The task is to determine whether it is possible to finish all courses.

We are given:
- `numCourses` - the total number of courses.
- `prerequisites` - a list of prerequisite relationships.

Each pair `[a, b]` means that course `a` requires course `b` to be completed first.

If the prerequisite relationships contain a directed cycle, it is impossible to complete all courses.

The function returns `True` if all courses can be completed, otherwise it returns `False`.

## 2. Graph Model

The problem can be represented as a directed graph.

- **Vertices:** Courses.
- **Edges:** Directed connections representing prerequisite relationships.

According to the problem, if course `b` is required before course `a`, the edge is:

```text
b → a
```

In my implementation, I store the edges in the opposite direction:

```text
a → b
```

This means each course points to its prerequisite.

This reversed representation is still valid for cycle detection because reversing every edge in a directed graph does not change whether a directed cycle exists.

## 3. Chosen Algorithm: DFS Cycle Detection

I use Depth-First Search (DFS) to detect cycles in the directed graph.

The implementation uses three main structures:

- `finished` - courses that have been completely processed.
- `visited` - courses currently in the active DFS path.
- `neighbors` - adjacency list storing the prerequisite relationships.

### Algorithm steps

1. Create empty sets `finished` and `visited`.
2. Build the adjacency list from the prerequisite pairs.
3. Start DFS from every course that has not been completely processed.
4. During DFS:
   - If a node is already in `finished`, return `True`.
   - If a node is already in `visited`, a cycle has been detected. Return `False`.
   - Add the current node to `visited`.
   - Recursively visit all its neighbors.
   - After processing all neighbors, move the node to `finished` and remove it from `visited`.
5. If every course is processed without detecting a cycle, return `True`.

## 4. Step-by-Step Worked Trace

### Example 1: Possible schedule

Input:

```python
numCourses = 3
prerequisites = [[1, 0], [2, 1]]
```

The graph stored by my implementation is:

```text
0 → 1 → 2
```

DFS starts from course `0`.

| Step | Current node | Visited | Finished |
|---|---:|---|---|
| 1 | 0 | `{0}` | `{}` |
| 2 | 1 | `{0, 1}` | `{}` |
| 3 | 2 | `{0, 1, 2}` | `{}` |
| 4 | 2 completed | `{0, 1}` | `{2}` |
| 5 | 1 completed | `{0}` | `{1, 2}` |
| 6 | 0 completed | `{}` | `{0, 1, 2}` |

No cycle is detected.

Output:

```text
True
```

All courses can be completed.

### Example 2: Impossible schedule

Input:

```python
numCourses = 2
prerequisites = [[1, 0], [0, 1]]
```

The graph stored by my implementation is:

```text
0 → 1
↑   ↓
└───┘
```

DFS starts from course `0`.

| Step | Current node | Visited | Result |
|---|---:|---|---|
| 1 | 0 | `{0}` | Continue |
| 2 | 1 | `{0, 1}` | Continue |
| 3 | 0 | `{0, 1}` | Cycle detected |

Node `0` is encountered again while it is still in the active DFS path.

Therefore, the algorithm returns:

```text
False
```

All courses cannot be completed.

## 5. Correctness Explanation

The algorithm works because it checks whether a node is encountered again during the current DFS path.

The `visited` set stores nodes that are currently being explored.

If DFS reaches a node that is already in `visited`, there is a directed path from that node back to itself. This means a directed cycle exists.

A directed cycle represents courses that depend on each other, making it impossible to complete all prerequisites.

The `finished` set stores nodes whose entire DFS exploration has been completed. These nodes do not need to be processed again.

If DFS processes every course without detecting a cycle, the schedule is possible.

## 6. Time and Space Complexity

Let:

- `V` - Number of courses.
- `E` - Number of prerequisite relationships.

**Time Complexity: O(V + E)**

Every course is processed at most once after being added to `finished`.

Every prerequisite relationship is checked during DFS.

Therefore, the total time complexity is O(V + E).

**Space Complexity: O(V + E)**

The adjacency list stores all vertices and edges. The `visited` and `finished` sets can each store up to V courses.

The recursive DFS call stack can also contain up to V courses.

Therefore, the total space complexity is O(V + E).

## 7. Edge Cases and Tests

| Test case | Expected result | Explanation |
|---|---|---|
| `numCourses = 2, prerequisites = [[1, 0]]` | `True` | One prerequisite, no cycle |
| `numCourses = 2, prerequisites = [[1, 0], [0, 1]]` | `False` | Two courses depend on each other |
| `numCourses = 3, prerequisites = []` | `True` | No prerequisites |
| `numCourses = 3, prerequisites = [[1, 0], [2, 1]]` | `True` | A valid chain of prerequisites |
| `numCourses = 4, prerequisites = [[1, 0], [2, 1], [0, 2]]` | `False` | A cycle exists among three courses |

## 8. LeetCode Evidence and Video

**LeetCode Submission:**  
[Add your Accepted submission link or screenshot here]

**Screen Recording:**  
[Add your 3–5 minute video link here]

The video demonstrates the directed graph model, DFS cycle detection, the `visited` and `finished` sets, example traces, and complexity analysis.
