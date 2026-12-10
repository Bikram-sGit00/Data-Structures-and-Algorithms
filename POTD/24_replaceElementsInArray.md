# 2295. Replace Elements in an Array

**LeetCode:** [2295. Replace Elements in an Array](https://leetcode.com/problems/replace-elements-in-an-array/)  
**Difficulty:** Medium  
**Topics:** Array, Hash Table, Simulation  
**Pattern:** Value-to-Index Mapping

---

## 1. Problem Overview

We are given:
- An integer array `nums` containing distinct elements.
- A 2D array `operations`, where each operation contains two numbers.

For every operation:

- `operations[i][0]` represents the number that needs to be replaced.
- `operations[i][1]` represents the new number.

We have to replace the old number with the new number and return the final updated array.

**Important:** The operations must be performed sequentially. Each operation uses the updated array from the previous operation.

### Example

**Input:**
```cpp
nums = {1, 2, 4, 6};
operations = {{1, 3}, {4, 7}, {6, 1}};
```

**Output:**
```cpp
{3, 2, 7, 1}
```

---

## 2. Intuition

The first idea that might come to mind is to search for the number in the array every time an operation is performed.

However, this is inefficient because we may have up to `10^5` operations.

Instead, we can use an `unordered_map` to store the index of every number.

**Our mapping will be:**

`Number → Index`

For example:

```cpp
nums = {1, 2, 4, 6};
```

The map will store:

| Key (Number) | Value (Index) |
|---|---|
| 1 | 0 |
| 2 | 1 |
| 4 | 2 |
| 6 | 3 |

Now, whenever we want to replace a number, we can directly find its index using the map instead of searching the entire array.

### Main idea

1. Store every number and its index in an `unordered_map`.
2. Iterate through the operations.
3. Find the index of the number that needs to be replaced.
4. Update the array at that index.
5. Update the map with the new number and its index.

---

## 3. Visual Representation

Let's understand how the array and map change during replacement.

**Initial Array:**

```text
Index:    0    1    2    3
        +----+----+----+----+
nums:   |  1 |  2 |  4 |  6 |
        +----+----+----+----+
```

**Initial Hash Map:**

```text
1 ──────> 0
2 ──────> 1
4 ──────> 2
6 ──────> 3
```

Now consider the operation:

```cpp
{1, 3}
```

We need to replace `1` with `3`.

- Find the index of `1` using `mpp[1]`.
- The index is `0`.
- Replace `nums[0]` with `3`.
- Store the new mapping `3 → 0`.

**Updated Array:**

```text
Index:    0    1    2    3
        +----+----+----+----+
nums:   |  3 |  2 |  4 |  6 |
        +----+----+----+----+
```

**Updated Map (relevant mappings):**

```text
1 ──────> 0   (old mapping, no longer needed)
2 ──────> 1
4 ──────> 2
6 ──────> 3
3 ──────> 0   (new mapping)
```

Notice that index `0` is now associated with the new number `3`.

This is the main idea behind the solution.

---

## 4. Approach: Hash Map (Value-to-Index Mapping)

### Step 1: Create the Hash Map

```cpp
unordered_map<int, int> mpp;

for(int i = 0; i < nums.size(); i++){
    mpp[nums[i]] = i;
}
```

We iterate through the original array and store each number along with its index.

For example:

```cpp
nums = {1, 2, 4, 6};
```

The map becomes:

```text
mpp = {
    {1, 0},
    {2, 1},
    {4, 2},
    {6, 3}
};
```

### Step 2: Iterate Through Operations

```cpp
for(auto &i : operations)
```

We use a range-based for loop to iterate through every operation.

Each `i` is a vector containing two integers:

```cpp
i[0] = old number
i[1] = new number
```

The `&` represents a reference, so we avoid creating unnecessary copies of the inner vectors.

### Step 3: Find the Old Number's Index

```cpp
int val = i[0];
int indx = mpp[val];
```

- `val` stores the number that needs to be replaced.
- `mpp[val]` retrieves its index from the hash map.

For example:

```cpp
val = 1;
indx = mpp[1]; // 0
```

### Step 4: Update the Array

```cpp
nums[indx] = i[1];
```

We replace the old number with the new number at the same index.

For example:

```cpp
nums[0] = 3;
```

The array becomes:

```cpp
{3, 2, 4, 6}
```

### Step 5: Update the Hash Map

```cpp
mpp[i[1]] = indx;
```

This is a very important step.

We assign the same index to the new number.

For example:

```cpp
mpp[3] = 0;
```

Why?

Because `3` has replaced `1` at index `0`. Therefore, the map must know that `3` is now located at index `0`.

We don't need to erase the old mapping for correctness because the problem guarantees that the replacement value does not currently exist in the array. Old mappings are simply no longer used.

---

## 5. Dry Run

**Input:**

```cpp
nums = {1, 2, 4, 6};

operations = {
    {1, 3},
    {4, 7},
    {6, 1}
};
```

Initial map:

```text
1 → 0
2 → 1
4 → 2
6 → 3
```

### Operation 1: Replace 1 with 3

```cpp
val = 1;
indx = mpp[1];  // 0

nums[0] = 3;
mpp[3] = 0;
```

Updated array:

```text
{3, 2, 4, 6}
```

### Operation 2: Replace 4 with 7

```cpp
val = 4;
indx = mpp[4];  // 2

nums[2] = 7;
mpp[7] = 2;
```

Updated array:

```text
{3, 2, 7, 6}
```

### Operation 3: Replace 6 with 1

```cpp
val = 6;
indx = mpp[6];  // 3

nums[3] = 1;
mpp[1] = 3;
```

Updated array:

```text
{3, 2, 7, 1}
```

### Final Result

```cpp
return nums;
```

```text
{3, 2, 7, 1}
```

**Notice something important:** In the third operation, we reuse the number `1`. Its previous mapping was `1 → 0`, but now `mpp[1] = 3` overwrites that old mapping.

This is why updating the map after every replacement is necessary.

---

## 6. C++ Solution

```cpp
class Solution {
public:
    vector<int> arrayChange(vector<int>& nums, vector<vector<int>>& operations) {
        unordered_map<int, int> mpp;

        // Store each number and its corresponding index
        for(int i = 0; i < nums.size(); i++){
            mpp[nums[i]] = i;
        }

        // Process every replacement operation
        for(auto &i : operations){

            int val = i[0];       // Value to be replaced

            int indx = mpp[val];  // Find the index of that value

            nums[indx] = i[1];    // Replace old value with new value

            mpp[i[1]] = indx;     // Assign the same index to the new value
        }

        return nums;
    }
};
```

---

## 7. Complexity Analysis

Let:
- `n` = number of elements in `nums`.
- `m` = number of replacement operations.

### Time Complexity: O(n + m) Average

**First loop:**

```cpp
for(int i = 0; i < nums.size(); i++){
    mpp[nums[i]] = i;
}
```

- Visits every element once.
- Each hash map insertion takes O(1) average time.

Time: **O(n)**

**Second loop:**

```cpp
for(auto &i : operations)
```

- Executes once for every operation.
- Each iteration performs a constant number of hash map accesses and array updates.
- Hash map operations take O(1) average time.

Time: **O(m)**

**Total Time Complexity:**

```text
O(n) + O(m) = O(n + m)
```

### Space Complexity: O(n + m)

The `unordered_map` stores the original numbers and can retain old mappings as new numbers are inserted.

Since this implementation does not erase old keys, it can contain up to O(n + m) distinct keys.

**Auxiliary Space: O(n + m)**

*Note: If we erase the old key after every replacement using `mpp.erase(val)`, the map stores only the currently present numbers, reducing auxiliary space to O(n).*

---


## 9. How to Recognize This Pattern in Interviews?

Look for these clues in a problem:

1. You need to repeatedly find an element in an array.
2. You need to perform multiple update or replacement operations.
3. You need to know the current index of an element.
4. The array elements are distinct, making value-to-index mapping straightforward.


## 11. Company Tags

| Company | Evidence I can verify | Recency |
|---|---|---|
| Amazon | Listed as an asking company by FleetCode and LeetPrime. | Exact recent frequency not verifiable |




