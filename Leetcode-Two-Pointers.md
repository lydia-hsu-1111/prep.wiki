# 🧭 Two Pointers Technique

## What Is It?

The **Two Pointers** technique uses two indices (pointers) to traverse a data structure — usually from opposite ends or with varying speed.

---

## When to Use

- Sorted arrays
- Comparing elements (e.g. palindrome check)
- Finding pairs (e.g. Two Sum)
- Merging two sorted lists
- Removing duplicates
- Partitioning problems

---

## Common Patterns

### 1. Opposite Ends (e.g. Two Sum II)
```python
left, right = 0, len(arr) - 1
while left < right:
    if arr[left] + arr[right] == target:
        return [left, right]
    elif arr[left] + arr[right] < target:
        left += 1
    else:
        right -= 1
```
### 2. Same Direction (e.g. Removing Duplicates)
```python
slow = 0
for fast in range(1, len(nums)):
    if nums[fast] != nums[slow]:
        slow += 1
        nums[slow] = nums[fast]
```
### 3. Fast & Slow Pointers (e.g. Linked List Cycle)
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        return True
```