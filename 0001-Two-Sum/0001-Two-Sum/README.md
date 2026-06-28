# 1. Two Sum

## Difficulty
Easy

## Problem

Given an integer array `nums` and an integer `target`, return the indices of the two numbers whose sum equals the target.

---

## Approaches

### 1. Brute Force

Compare every pair of elements until the target sum is found.

- **Time Complexity:** O(n²)
- **Space Complexity:** O(1)

### 2. Hash Table (Optimal)

Use a `Dictionary<int, int>` to store previously visited numbers and their indices.  
For each element, check whether its complement (`target - currentNumber`) already exists in the dictionary.

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## Language

- C#

---

## Solution

# 1. Two Sum

## Difficulty
Easy

## Problem

Given an integer array `nums` and an integer `target`, return the indices of the two numbers whose sum equals the target.

---

## Approaches

### 1. Brute Force

Compare every pair of elements until the target sum is found.

- **Time Complexity:** O(n²)
- **Space Complexity:** O(1)

### 2. Hash Table (Optimal)

Use a `Dictionary<int, int>` to store previously visited numbers and their indices.  
For each element, check whether its complement (`target - currentNumber`) already exists in the dictionary.

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## Language

- C#

---

## Solution

- `Solution.cs`
