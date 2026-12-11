---
title: "Big-O Notation Explained with Java Examples"
description: "A clear explanation of time and space complexity: what Big-O measures, the common complexity classes with Java code, and how to analyse your own solutions."
date: 2026-12-11
weight: 12
category: "Fundamentals"
thumbnail: "/images/articles/big-o-notation-explained-with-java-examples.svg"
icon: "trending-up"
area: "dsa"
author: "Srikanth"
---

Big-O notation is the shared language developers use to talk about how code scales. In interviews you are expected to state the complexity of every solution. In real projects it is the difference between an endpoint that responds in 20 milliseconds and one that times out when your data grows from a thousand rows to a million.

This guide explains Big-O without heavy mathematics, using short Java examples you can reason about yourself.

## What Big-O actually measures

Big-O describes **how the amount of work grows as the input grows**. It does not tell you how many milliseconds a method takes. Instead, it answers: "if I double the input, what happens to the work?"

Two simplifications make Big-O useful:

- **Drop constants.** A loop that does `3n` operations and one that does `n` operations are both O(n). Constants depend on hardware and implementation; growth rate does not.
- **Keep only the dominant term.** `n² + 5n + 100` is O(n²), because for large `n` the `n²` term dwarfs the rest.

By convention, Big-O usually refers to the **worst case** unless stated otherwise.

## The common complexity classes

### O(1): constant time

The work does not depend on input size.

```java
int first(int[] arr) {
    return arr[0];
}
```

Reading an array element by index, pushing to a stack, and (on average) a `HashMap.get()` are all O(1).

### O(log n): logarithmic time

Each step cuts the remaining work by a constant fraction, usually in half.

```java
int binarySearch(int[] sorted, int target) {
    int lo = 0, hi = sorted.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;   // avoids int overflow
        if (sorted[mid] == target) return mid;
        if (sorted[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

Searching one million sorted items takes at most about 20 comparisons, because 2²⁰ is roughly one million. That is the power of logarithmic algorithms.

### O(n): linear time

The work grows in direct proportion to input size, typically a single pass.

```java
int max(int[] arr) {
    int best = Integer.MIN_VALUE;
    for (int x : arr) best = Math.max(best, x);
    return best;
}
```

### O(n log n): linearithmic time

This is the cost of efficient comparison sorting, such as merge sort, and of `Arrays.sort()` on objects. Many interview solutions are "sort first, then do a linear pass", giving O(n log n) overall.

### O(n²): quadratic time

Usually a loop inside a loop over the same data.

```java
boolean hasDuplicate(int[] arr) {
    for (int i = 0; i < arr.length; i++)
        for (int j = i + 1; j < arr.length; j++)
            if (arr[i] == arr[j]) return true;
    return false;
}
```

For 10,000 elements this is about 50 million comparisons. For one million elements it is about 500 billion, which is far too slow.

### O(2ⁿ) and O(n!): exponential and factorial time

These appear in brute-force recursion that explores every subset or every ordering. A naive recursive Fibonacci is O(2ⁿ). Generating every permutation of a string is O(n!). They are acceptable only for very small inputs, which is exactly why techniques like memoisation exist.

## Improving complexity with the right data structure

Most "optimise this" interview moments come down to choosing a better data structure. The duplicate check above becomes linear with a `HashSet`:

```java
boolean hasDuplicate(int[] arr) {
    Set<Integer> seen = new HashSet<>();
    for (int x : arr) {
        if (!seen.add(x)) return true;   // add() returns false if already present
    }
    return false;
}
```

We traded **space** for **time**: the set uses O(n) extra memory, but the running time drops from O(n²) to O(n). Recognising this trade-off is a skill interviewers look for. Our guide on [choosing the right data structure](/articles/choosing-the-right-data-structure/) goes deeper into these decisions.

## Space complexity

Space complexity measures the **extra memory** an algorithm uses as input grows, not counting the input itself.

- Reversing an array in place with two indices uses O(1) extra space.
- Copying the array into a new list uses O(n).
- A recursive function uses stack space proportional to its maximum recursion depth. Recursive depth-first search on a tree of height `h` uses O(h) space, which can be O(n) for a completely unbalanced tree.

## How to analyse your own code quickly

Use this checklist whenever you finish a solution:

1. **Count the loops over the input.** Sequential loops add (O(n) + O(n) = O(n)). Nested loops multiply (O(n) × O(n) = O(n²)).
2. **Look for halving.** If the search space shrinks by half each iteration, there is a log factor.
3. **Check library calls.** `Arrays.sort()` is O(n log n). `list.contains()` on an `ArrayList` is O(n), not O(1). `String` concatenation in a loop can be O(n²) because strings are immutable; use `StringBuilder` instead.
4. **For recursion, count calls times work per call.** A function that calls itself twice per level, `n` levels deep, makes about 2ⁿ calls.
5. **Write down space separately.** Note any extra collections, and the recursion depth.

## Amortised complexity

Some operations are usually cheap but occasionally expensive. Adding to an `ArrayList` is normally O(1), but when the internal array fills up, Java allocates a larger array and copies everything, which is O(n). Because the capacity grows by a constant factor each time, the expensive copies are rare enough that the **average cost per add over many operations is O(1)**. This is called amortised O(1).

## What input sizes tell you

Problem constraints are a strong hint about the expected complexity. As a rough rule for a typical one-second limit:

| Input size (n) | Acceptable complexity |
|---|---|
| up to about 10 | O(n!) or O(2ⁿ) |
| up to about 20 | O(2ⁿ) |
| up to about 500 | O(n³) |
| up to about 5,000 | O(n²) |
| up to about 10⁶ | O(n log n) or O(n) |
| larger than 10⁸ | O(log n) or O(1) |

If a problem says `n ≤ 10⁵`, an O(n²) solution is almost certainly too slow, and you should look for something in the O(n log n) range.

## Practise

Take any problem on [CSRGO DSA](https://dsa.csrgo.com/problems/), write a brute-force solution, state its complexity, and then try to improve it. Each problem page lists the target time and space complexity so you can check your analysis. Good examples for this exercise are [Two Sum](https://dsa.csrgo.com/problems/two-sum/), [Maximum Subarray (Kadane)](https://dsa.csrgo.com/problems/maximum-subarray-kadane/) and [Longest Consecutive Sequence](https://dsa.csrgo.com/problems/longest-consecutive-sequence/).
