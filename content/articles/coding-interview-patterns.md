---
title: "12 Coding Interview Patterns and How to Recognise Them"
description: "The recurring patterns behind most coding interview questions, the clues in a problem statement that point to each, and a Java template to start from."
date: 2026-12-11
weight: 14
category: "Interview Prep"
thumbnail: "/images/articles/coding-interview-patterns.svg"
icon: "puzzle"
area: "dsa"
author: "Srikanth"
---

After solving a few hundred problems, something becomes obvious: you keep writing the same handful of solutions with different variable names. Those repeated shapes are **patterns**. Learning to recognise them is the fastest way to get better at coding interviews, because it turns an unfamiliar question into a familiar one.

For each pattern below you will find the **clues** in a problem statement that suggest it, a short **template**, and problems on [CSRGO DSA](https://dsa.csrgo.com/problems/) to practise.

## 1. Hash map lookup

**Clues:** "find a pair", "has this appeared before", "count occurrences", "group items that share a property".

Store what you have seen so far in a `HashMap` or `HashSet`, then check each new element against it in O(1).

```java
Map<Integer, Integer> seen = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int need = target - nums[i];
    if (seen.containsKey(need)) return new int[]{seen.get(need), i};
    seen.put(nums[i], i);
}
```

**Practise:** [Two Sum](https://dsa.csrgo.com/problems/two-sum/), [Group Anagrams](https://dsa.csrgo.com/problems/group-anagrams/), [Longest Consecutive Sequence](https://dsa.csrgo.com/problems/longest-consecutive-sequence/).

## 2. Two pointers

**Clues:** the input is **sorted**, or you compare elements from both ends; "pair with sum", "remove duplicates in place", "palindrome".

```java
int lo = 0, hi = arr.length - 1;
while (lo < hi) {
    int sum = arr[lo] + arr[hi];
    if (sum == target) return true;
    if (sum < target) lo++; else hi--;
}
```

**Practise:** [Container With Most Water](https://dsa.csrgo.com/problems/container-with-most-water/), [Pythagorean Triplet](https://dsa.csrgo.com/problems/pythagorean-triplet/).

## 3. Sliding window

**Clues:** "longest or shortest **contiguous** sub-array or substring", "at most K distinct", "window of size K".

Grow the window on the right. When it becomes invalid, shrink it from the left. Each element enters and leaves once, so the whole pass is O(n).

```java
int left = 0, best = 0;
for (int right = 0; right < s.length(); right++) {
    // add s.charAt(right) to window state
    while (/* window invalid */ false) {
        // remove s.charAt(left) from window state
        left++;
    }
    best = Math.max(best, right - left + 1);
}
```

**Practise:** [Longest Substring Without Repeating Characters](https://dsa.csrgo.com/problems/longest-substring-without-repeating-characters/), [Minimum Size Subarray Sum](https://dsa.csrgo.com/problems/minimum-size-subarray-sum/), [Longest Repeating Character Replacement](https://dsa.csrgo.com/problems/longest-repeating-character-replacement/).

## 4. Prefix sums

**Clues:** many "sum of range i..j" queries; "sub-array with sum equal to K".

Precompute `prefix[i]` = sum of the first `i` elements. Any range sum is then `prefix[j + 1] - prefix[i]` in O(1).

**Practise:** [Range Sum Query (Immutable)](https://dsa.csrgo.com/problems/range-sum-query-immutable/), [Find Pivot Index](https://dsa.csrgo.com/problems/find-pivot-index/).

## 5. Binary search (including on the answer)

**Clues:** sorted input; "minimum possible maximum"; "smallest value such that a condition holds"; constraints up to 10⁹.

If you can write a function `canAchieve(x)` that is false and then true as `x` grows, binary search over `x`.

```java
int lo = minPossible, hi = maxPossible;
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (canAchieve(mid)) hi = mid; else lo = mid + 1;
}
return lo;
```

**Practise:** [Binary Search](https://dsa.csrgo.com/problems/binary-search/), [Minimum in Rotated Sorted Array](https://dsa.csrgo.com/problems/minimum-in-rotated-sorted-array/), [Median of Two Sorted Arrays](https://dsa.csrgo.com/problems/median-of-two-sorted-arrays/).

## 6. Monotonic stack

**Clues:** "next greater", "next smaller", "previous greater", "span", "largest rectangle".

Keep a stack of indices whose values are in increasing or decreasing order. When a new element breaks the order, pop and resolve the answers for the popped elements.

**Practise:** [Next Greater Element](https://dsa.csrgo.com/problems/next-greater-element/), [Daily Temperatures](https://dsa.csrgo.com/problems/daily-temperatures/), [Online Stock Span](https://dsa.csrgo.com/problems/online-stock-span/).

## 7. Fast and slow pointers

**Clues:** linked list cycle, middle of a list, "find the duplicate number" with O(1) extra space.

One pointer moves one step at a time, the other moves two. If there is a cycle, they meet. When the fast pointer reaches the end, the slow pointer is at the middle.

**Practise:** [Detect Cycle](https://dsa.csrgo.com/problems/detect-cycle/), [Middle of Linked List](https://dsa.csrgo.com/problems/middle-of-linked-list/), [Find Duplicate Number](https://dsa.csrgo.com/problems/find-duplicate-number/).

## 8. Tree depth-first search

**Clues:** almost any binary tree problem: height, diameter, path sums, validating a BST.

Decide what each node must **return to its parent**, compute it from the children's results, and optionally update a global answer along the way.

```java
int height(TreeNode node) {
    if (node == null) return 0;
    return 1 + Math.max(height(node.left), height(node.right));
}
```

**Practise:** [Diameter of Binary Tree](https://dsa.csrgo.com/problems/diameter-binary-tree/), [Balanced Binary Tree](https://dsa.csrgo.com/problems/balanced-binary-tree/), [Binary Tree Maximum Path Sum](https://dsa.csrgo.com/problems/binary-tree-maximum-path-sum/).

## 9. Breadth-first search

**Clues:** "shortest path" in an **unweighted** graph or grid, "minimum number of steps", "level by level".

```java
Deque<int[]> queue = new ArrayDeque<>();
queue.offer(start);
boolean[][] visited = new boolean[rows][cols];
visited[start[0]][start[1]] = true;
int steps = 0;
while (!queue.isEmpty()) {
    for (int size = queue.size(); size > 0; size--) {
        int[] cell = queue.poll();
        // if cell is the target, return steps
        // otherwise offer unvisited neighbours and mark them visited
    }
    steps++;
}
```

**Practise:** [Number of Islands](https://dsa.csrgo.com/problems/number-of-islands/), [Level Order Binary Tree](https://dsa.csrgo.com/problems/level-order-binary-tree/), [Number of Enclaves](https://dsa.csrgo.com/problems/number-of-enclaves/).

## 10. Topological sort

**Clues:** "prerequisites", "order of tasks with dependencies", "is it possible to finish".

Count the incoming edges for each node, start with nodes that have none, and remove them one at a time (Kahn's algorithm). If you cannot process every node, the graph has a cycle.

**Practise:** [Course Schedule](https://dsa.csrgo.com/problems/course-schedule/), [Course Schedule II](https://dsa.csrgo.com/problems/course-schedule-ii/), [Alien Dictionary](https://dsa.csrgo.com/problems/alien-dictionary/).

## 11. Backtracking

**Clues:** "generate all", "every combination", "every permutation", "place N items so that…".

Build a candidate step by step. At each step, try every choice, recurse, then **undo** the choice before trying the next one.

```java
void backtrack(List<Integer> path, int start) {
    result.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(path, i + 1);
        path.remove(path.size() - 1);   // undo
    }
}
```

**Practise:** [Combination Sum](https://dsa.csrgo.com/problems/combination-sum/), [Print Permutations](https://dsa.csrgo.com/problems/print-permutations/), [N-Queens](https://dsa.csrgo.com/problems/n-queens/).

## 12. Dynamic programming

**Clues:** "number of ways", "minimum cost", "maximum value", and a problem that breaks into **overlapping** smaller versions of itself.

Define the state in words, write the transition, set base cases, and fill the table in the right order. Starting with a recursive solution and adding memoisation is a perfectly valid route in an interview.

**Practise:** [Climbing Stairs](https://dsa.csrgo.com/problems/climbing-stairs/), [House Robber](https://dsa.csrgo.com/problems/house-robber/), [Edit Distance](https://dsa.csrgo.com/problems/edit-distance/), [Longest Increasing Subsequence](https://dsa.csrgo.com/problems/longest-increasing-subsequence/).

## How to train pattern recognition

1. **Label every problem you solve** with its pattern in your notes. The [CSRGO DSA notes](https://dsa.csrgo.com/notes/) page is a convenient place to keep these, stored privately in your browser.
2. **Read the constraints first.** Input size often rules out half the patterns immediately. See the table in our [Big-O guide](/articles/big-o-notation-explained-with-java-examples/).
3. **Practise mixed sets.** Once you know several patterns, solve problems without knowing in advance which pattern applies. That is what a real interview feels like.
4. **Explain the clue out loud.** "The input is sorted and we need a pair, so I'll try two pointers" is exactly the kind of reasoning interviewers want to hear.

To put these patterns into a schedule, follow the [8-week Java DSA interview plan](/articles/java-dsa-interview-preparation-plan/).
