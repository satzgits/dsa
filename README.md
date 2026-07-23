# DSA for ML/AI Engineer Interviews

## What Level of DSA Do You Need?

ML Engineer interviews are NOT the same as SWE interviews at FAANG. You won't be asked DP, complex graphs, or system design. The focus is on fundamentals.

### What You'll Be Asked

| Topic | Frequency | Max Difficulty |
|-------|-----------|---------------|
| Arrays & Strings | Very High | Medium (sliding window, two pointers) |
| HashMaps / Dicts | Very High | Easy-Medium (frequency counting) |
| Recursion / DFS | Medium | Easy (tree traversal) |
| Sorting | Medium | Know how sort works, not implement |
| Time/Space Complexity | High | Compute Big O of your code |
| Linked Lists | Low | Basic reversal, detection |
| Stacks / Queues | Low | Basic problems |

### What You WON'T Be Asked

- Dynamic Programming (DP)
- Advanced Graphs (Dijkstra, Floyd-Warshall, Bellman-Ford)
- Complex Trees (AVL, Red-Black, Segment Trees)
- System Design / Distributed Systems
- Bit Manipulation

### Where ML Interviews Differ from SWE

| SWE Interview | ML Interview |
|--------------|-------------|
| LeetCode Hard DP | LeetCode Easy-Medium Arrays |
| System Design | Your project deep-dive |
| Complex algorithms | ML fundamentals (loss functions, bias-variance) |
| Optimizing to O(n) | Writing correct, readable code |
| Multiple LC rounds | 1 coding round + 1 ML theory + 1 project discussion |

### How to Prep (Time Split)

- **70%** — ML fundamentals, your projects, math (probability)
- **30%** — LeetCode Easy / Medium (Arrays, Strings, HashMaps only)

---

# DSA Cheat Sheet — Python + C Side by Side

---

## 1. Time & Space Complexity

How to compute Big O: count the nested loops.

| Pattern | Complexity | Example |
|---------|-----------|---------|
| Single loop | O(n) | `for i in range(n):` |
| Nested loops (same input) | O(n²) | `for i..: for j..:` |
| Two loops (not nested) | O(n + m) = O(n) | sequential |
| Divide in half each time | O(log n) | binary search |
| Loop × log n | O(n log n) | mergesort, heapsort |

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)
```

---

## 2. Arrays

**Definition:** Contiguous block of memory storing elements of the same type.

**Methodology:**
- Use two pointers (left & right) for sorted array problems
- Use sliding window for subarray/substring problems
- Prefix sums for range sum queries

| Python | C |
|--------|---|
| ```python
arr = [1, 2, 3, 4, 5]
# Two pointers
l, r = 0, len(arr)-1
while l < r:
    if condition:
        l += 1
    else:
        r -= 1

# Sliding window
window = 0
for r in range(len(arr)):
    window += arr[r]
    if r >= k-1:
        # process window
        window -= arr[l]
        l += 1

# Prefix sum
pref = [0]
for x in arr:
    pref.append(pref[-1] + x)
# sum(i..j) = pref[j+1] - pref[i]
``` | ```c
int arr[] = {1, 2, 3, 4, 5};
int n = sizeof(arr)/sizeof(arr[0]);

// Two pointers
int l = 0, r = n-1;
while (l < r) {
    if (condition) l++;
    else r--;
}

// Prefix sum
int pref[n+1];
pref[0] = 0;
for (int i = 0; i < n; i++)
    pref[i+1] = pref[i] + arr[i];
// sum(i..j) = pref[j+1] - pref[i]
``` |

---

## 3. Strings

**Definition:** Array of characters terminated by null (`\0` in C).

**Methodology:**
- Convert to list in Python (strings are immutable)
- Use two pointers for palindrome checks
- Use sliding window for longest substring problems

| Python | C |
|--------|---|
| ```python
s = "hello"
# Reverse
rev = s[::-1]

# Palindrome check
def is_pal(s):
    l, r = 0, len(s)-1
    while l < r:
        if s[l] != s[r]:
            return False
        l, r = l+1, r-1
    return True

# Count chars
from collections import Counter
freq = Counter(s)

# Substring
sub = s[1:4]  # "ell"
``` | ```c
char s[] = "hello";
int n = strlen(s);

// Reverse in-place
int l = 0, r = n-1;
while (l < r) {
    char tmp = s[l];
    s[l++] = s[r];
    s[r--] = tmp;
}

// Count freq
int freq[256] = {0};
for (int i = 0; i < n; i++)
    freq[(int)s[i]]++;
``` |

---

## 4. HashMaps (Dictionaries)

**Definition:** Key-value store with O(1) average lookup.

**Methodology:**
- Use for frequency counting
- Use for "complement" / "pair sum" problems
- Use for caching / memoization

| Python | C |
|--------|---|
| ```python
# Frequency counter
freq = {}
for x in arr:
    freq[x] = freq.get(x, 0) + 1

# Two-sum
seen = {}
for i, x in enumerate(arr):
    comp = target - x
    if comp in seen:
        return [seen[comp], i]
    seen[x] = i

# Default dict
from collections import defaultdict
groups = defaultdict(list)
groups[key].append(val)
``` | ```c
#include <stdlib.h>
#include <string.h>
// C has no built-in HashMap.
// Use a simple struct array for small n:
typedef struct {
    int key, val;
} Pair;
Pair map[1000];
int map_size = 0;

void put(int k, int v) {
    for (int i = 0; i < map_size; i++)
        if (map[i].key == k) { map[i].val = v; return; }
    map[map_size].key = k;
    map[map_size++].val = v;
}
int get(int k) {
    for (int i = 0; i < map_size; i++)
        if (map[i].key == k) return map[i].val;
    return -1;
}
// In interviews, explain the concept.
// Python is preferred for ML interviews.
``` |

**Note:** In ML interviews, they'll let you use Python. C HashMaps are impractical to write from scratch. Use Python.

---

## 5. Linked Lists

**Definition:** Nodes where each node points to the next. Singly or doubly linked.

**Methodology:**
- Traverse with `while head:`
- Reverse by tracking prev/curr/next
- Detect cycle with fast & slow pointers

| Python | C |
|--------|---|
| ```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# Reverse
def reverse(head):
    prev = None
    curr = head
    while curr:
        nxt = curr.next
        curr.next = prev
        prev = curr
        curr = nxt
    return prev

# Cycle detection
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
``` | ```c
struct Node {
    int val;
    struct Node* next;
};

// Reverse
struct Node* reverse(struct Node* head) {
    struct Node* prev = NULL;
    struct Node* curr = head;
    while (curr) {
        struct Node* nxt = curr->next;
        curr->next = prev;
        prev = curr;
        curr = nxt;
    }
    return prev;
}

// Cycle detection
int has_cycle(struct Node* head) {
    struct Node *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return 1;
    }
    return 0;
}
``` |

---

## 6. Stacks & Queues

**Definition:**
- Stack: LIFO (Last In, First Out) — like a stack of plates
- Queue: FIFO (First In, First Out) — like a line at a counter

**Methodology:**
- Stack: use for matching brackets, undo operations, DFS
- Queue: use for BFS, level-order traversal

| Python | C |
|--------|---|
| ```python
# Stack (list)
stack = []
stack.append(1)   # push
top = stack[-1]   # peek
val = stack.pop() # pop

# Queue (collections.deque)
from collections import deque
q = deque()
q.append(1)       # enqueue
front = q[0]      # peek
val = q.popleft() # dequeue

# BFS template
from collections import deque
def bfs(start, neighbors):
    visited = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        for nbr in neighbors(node):
            if nbr not in visited:
                visited.add(nbr)
                q.append(nbr)
``` | ```c
// Stack (array-based)
#define MAX 1000
int stack[MAX], top = -1;
void push(int v) { stack[++top] = v; }
int pop() { return stack[top--]; }
int peek() { return stack[top]; }
int empty() { return top == -1; }

// Queue (array-based)
int q[MAX], front = 0, rear = 0;
void enqueue(int v) { q[rear++] = v; }
int dequeue() { return q[front++]; }
int q_empty() { return front == rear; }
``` |

---

## 7. Recursion & Trees

**Definition:** Recursion = function calls itself. Tree = hierarchical structure with root + children.

**Methodology:**
- Always define base case first
- Recursive case: solve smaller subproblem
- DFS: explore as deep as possible before backtracking
- Binary tree: left < root < right

| Python | C |
|--------|---|
| ```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

# DFS traversals
def inorder(root):
    if not root: return
    inorder(root.left)
    print(root.val)
    inorder(root.right)

def preorder(root):
    if not root: return
    print(root.val)
    preorder(root.left)
    preorder(root.right)

def postorder(root):
    if not root: return
    postorder(root.left)
    postorder(root.right)
    print(root.val)

# Max depth
def max_depth(root):
    if not root: return 0
    return 1 + max(max_depth(root.left),
                   max_depth(root.right))

# BFS / level order
from collections import deque
def level_order(root):
    if not root: return []
    q = deque([root])
    result = []
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        result.append(level)
    return result

# Is BST valid?
def is_valid_bst(root, lo=float('-inf'), hi=float('inf')):
    if not root: return True
    if root.val <= lo or root.val >= hi:
        return False
    return (is_valid_bst(root.left, lo, root.val) and
            is_valid_bst(root.right, root.val, hi))
``` | ```c
struct TreeNode {
    int val;
    struct TreeNode *left, *right;
};

void inorder(struct TreeNode* root) {
    if (!root) return;
    inorder(root->left);
    printf("%d ", root->val);
    inorder(root->right);
}

int max_depth(struct TreeNode* root) {
    if (!root) return 0;
    int left = max_depth(root->left);
    int right = max_depth(root->right);
    return 1 + (left > right ? left : right);
}

int is_valid_bst(struct TreeNode* root,
                 long lo, long hi) {
    if (!root) return 1;
    if (root->val <= lo || root->val >= hi)
        return 0;
    return is_valid_bst(root->left, lo, root->val) &&
           is_valid_bst(root->right, root->val, hi);
}
``` |

---

## 8. Sorting & Searching

**Definition:**
- Sorting: arranging elements in order
- Searching: finding an element in a collection

**Methodology:**
- Binary search works on sorted arrays — O(log n)
- Python's `sorted()` is Timsort O(n log n)
- Know that sort exists, rarely implement from scratch

| Python | C |
|--------|---|
| ```python
# Sorting
arr.sort()               # in-place
sorted_arr = sorted(arr) # new list
arr.sort(reverse=True)   # descending
arr.sort(key=lambda x: x[1])  # by 2nd element

# Binary search (sorted array)
def binary_search(arr, target):
    l, r = 0, len(arr)-1
    while l <= r:
        mid = (l + r) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            l = mid + 1
        else:
            r = mid - 1
    return -1

# Built-in
import bisect
idx = bisect.bisect_left(arr, target)
``` | ```c
int cmp(const void* a, const void* b) {
    return *(int*)a - *(int*)b;  // ascending
}
qsort(arr, n, sizeof(int), cmp);

// Binary search
int binary_search(int arr[], int n, int t) {
    int l = 0, r = n-1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (arr[mid] == t) return mid;
        if (arr[mid] < t) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
``` |

---

## 9. Matrix / 2D Array

**Definition:** Array of arrays — grid with rows and columns.

**Methodology:**
- Nested loops: outer = rows, inner = columns
- Direction arrays for 4-directional / 8-directional traversal
- Boundary checks: `0 <= r < rows and 0 <= c < cols`

| Python | C |
|--------|---|
| ```python
matrix = [[1,2,3],[4,5,6],[7,8,9]]
rows, cols = len(matrix), len(matrix[0])

# Traverse
for r in range(rows):
    for c in range(cols):
        print(matrix[r][c])

# 4-directional DFS
dirs = [(0,1),(0,-1),(1,0),(-1,0)]
def dfs(r, c, visited):
    if (r,c) in visited: return
    visited.add((r,c))
    for dr, dc in dirs:
        nr, nc = r+dr, c+dc
        if 0 <= nr < rows and 0 <= nc < cols:
            dfs(nr, nc, visited)

# Transpose
transpose = [[matrix[c][r]
    for c in range(cols)]
    for r in range(rows)]
``` | ```c
int rows = 3, cols = 3;
int matrix[3][3] = {{1,2,3},{4,5,6},{7,8,9}};

int dr[] = {0,0,1,-1};
int dc[] = {1,-1,0,0};

void dfs(int r, int c, int visited[][3]) {
    if (visited[r][c]) return;
    visited[r][c] = 1;
    for (int d = 0; d < 4; d++) {
        int nr = r + dr[d], nc = c + dc[d];
        if (nr >= 0 && nr < rows &&
            nc >= 0 && nc < cols)
            dfs(nr, nc, visited);
    }
}
``` |

---

## 10. Common Interview Patterns

| Pattern | When to Use | Template |
|---------|-------------|----------|
| **Two Pointers** | Sorted array, palindrome | `l=0, r=n-1 while l<r:` |
| **Sliding Window** | Subarray/substring with constraint | expand `r`, shrink `l` |
| **Fast & Slow** | Cycle detection, middle of list | `slow=slow.next, fast=fast.next.next` |
| **Prefix Sum** | Range sum queries | `pref[i+1] = pref[i] + arr[i]` |
| **Frequency Counter** | Duplicates, anagrams, complements | `freq[x] = freq.get(x,0)+1` |
| **BFS** | Shortest path, level order | queue with `popleft()` |
| **DFS** | All paths, connected components | recursive or stack |
| **Binary Search** | Sorted search, "find minimum" | `l <= r` with mid |

---

# Sample DSA Questions Asked in ML Interviews

These are actual problems reported on Glassdoor / LeetCode discussion for ML Engineer roles (not SWE).

### Level: Easy

| # | Question | Topic | Pattern |
|---|----------|-------|---------|
| 1 | `Two Sum` — find pair that adds to target | Array, HashMap | Complement lookup |
| 2 | `Valid Palindrome` — check if string is palindrome | String, Two Pointers | Left-right pointers |
| 3 | `Reverse a Linked List` | Linked List | Prev-curr-next |
| 4 | `Max Depth of Binary Tree` | Tree | Recursion |
| 5 | `Contains Duplicate` — any value appears twice | Array, Set | Hash set |
| 6 | `First Unique Character` in a string | String, HashMap | Frequency counter |
| 7 | `Valid Parentheses` — match brackets `(){}[]` | Stack | Push open, pop on close |
| 8 | `Best Time to Buy and Sell Stock` — max profit | Array | Track min price |
| 9 | `Merge Two Sorted Arrays` | Array | Two pointers |
| 10 | `Find Missing Number` in 1..n | Array | Sum formula or XOR |

### Level: Medium

| # | Question | Topic | Pattern |
|---|----------|-------|---------|
| 11 | `Longest Substring Without Repeating Characters` | String | Sliding window + set |
| 12 | `Product of Array Except Self` | Array | Prefix + suffix products |
| 13 | `3 Sum` — find triplets that sum to 0 | Array | Sort + two pointers |
| 14 | `Binary Tree Level Order Traversal` | Tree | BFS with queue |
| 15 | `Kth Largest Element in Array` | Array | Quickselect or heap |
| 16 | `Group Anagrams` | String, HashMap | Sorted string as key |
| 17 | `Subarray Sum Equals K` | Array, HashMap | Prefix sum + freq map |
| 18 | `Number of Islands` — count connected 1s in grid | Matrix | DFS / BFS traversal |
| 19 | `Validate Binary Search Tree` | Tree | In-order or range check |
| 20 | `Course Schedule` — can all courses be taken? | Graph | Topological sort (BFS / Kahn's) |

### ML-Specific Coding Questions

These test ML implementation, not algorithmic cleverness:

| # | Question | What They Test |
|---|----------|---------------|
| 21 | Write k-fold cross validation from scratch | Understanding of train/val splits |
| 22 | Implement Euclidean distance matrix | NumPy broadcasting or loops |
| 23 | Write confusion matrix + F1 score | Classification metrics |
| 24 | Implement one-hot encoding manually | Feature engineering |
| 25 | Write a simple linear regression using gradient descent | ML fundamentals + numpy |
| 26 | Normalize/standardize a dataset (MinMax, Z-score) | Preprocessing |
| 27 | Implement binary cross-entropy loss | Loss functions |
| 28 | Write a function to generate random train/test split | Data splitting |
| 29 | Implement accuracy, precision, recall from scratch | Evaluation metrics |
| 30 | Write a simple data augmentation: rotate/flip image | CV basics (for CV roles) |

---

## Quick Reference — Must-Know for ML Interviews

### 5 Most Common Code Patterns

```python
# 1. Two Sum (HashMap)
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i

# 2. Binary Search
def binary_search(arr, target):
    l, r = 0, len(arr) - 1
    while l <= r:
        m = (l + r) // 2
        if arr[m] == target: return m
        if arr[m] < target: l = m + 1
        else: r = m - 1
    return -1

# 3. BFS on Grid (Number of Islands)
def num_islands(grid):
    rows, cols = len(grid), len(grid[0])
    visited = set()
    dirs = [(0,1),(0,-1),(1,0),(-1,0)]
    def dfs(r, c):
        if (r,c) in visited or grid[r][c]=='0': return
        visited.add((r,c))
        for dr,dc in dirs:
            nr,nc = r+dr, c+dc
            if 0<=nr<rows and 0<=nc<cols:
                dfs(nr,nc)
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r,c) not in visited:
                dfs(r,c)
                count += 1
    return count

# 4. Sliding Window
def longest_substring(s):
    chars = set()
    l = 0
    max_len = 0
    for r in range(len(s)):
        while s[r] in chars:
            chars.remove(s[l])
            l += 1
        chars.add(s[r])
        max_len = max(max_len, r - l + 1)
    return max_len

# 5. Tree Traversal (DFS + BFS)
def inorder(root):
    return inorder(root.left) + [root.val] + inorder(root.right) if root else []

from collections import deque
def level_order(root):
    if not root: return []
    q = deque([root])
    res = []
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        res.append(level)
    return res
```

---

## Final Advice

- **You don't need to be a LeetCode god.** ML interviews test whether you can write clean, correct code — not whether you can solve obscure competitive programming problems.
- **If stuck, talk through it.** Explain your thought process: "I think this is a sliding window problem because we need a contiguous subarray with a constraint."
- **Start with brute force, then optimize.** Get a working solution first, then ask "how can I make this faster?"
- **Practice the ML-specific questions (21-30).** These are what actually separate ML candidates from SWE candidates.
- **Python is fine.** Don't use C in an ML interview unless they specifically ask for it.
