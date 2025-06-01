```python
def recursive_function(node):
    # Base case
    if node is None:
        return base_case_value
    
    # Recursive calls
    left_result = recursive_function(node.left)
    right_result = recursive_function(node.right)
    
    # Early exit condition (optional)
    if some_condition_based_on(left_result, right_result):
        return special_value_or_flag
    
    # Combine left, right and current node's value for result
    result = combine(left_result, right_result, node.val)
    
    return result
```

Compare Leetcode 124 and 543

## Tips to master post-order tree problems:
1. Draw the tree and label return values from left and right subtrees.
2. Clearly identify what your recursive function returns at each node.
3. Keep a global variable outside recursion for things like max values.
4. Write base cases first (null nodes).
5. Practice breaking down problems into “solve left subtree”, “solve right subtree”, “combine results” pattern.