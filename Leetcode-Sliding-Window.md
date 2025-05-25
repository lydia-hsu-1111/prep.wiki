## Sliding Window

- **Purpose**: Operate on contiguous subarrays (or subranges).
- **Structure**:
  - One pointer expands the window (`right`).
  - One pointer shrinks the window (`left`) when a condition is met.
- **Used for**:
  - Subarray sums
  - Longest/shortest window with a condition
  - Frequency/count within a range

**Example** (Minimum Subarray Length):
```python
left = 0
for right in range(len(nums)):
    curr_sum += nums[right]
    while curr_sum >= target:
        min_len = min(min_len, right - left + 1)
        curr_sum -= nums[left]
        left += 1
```