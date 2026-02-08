# DSA_Notes
Google Notes

1️⃣ Two Sum (Easy)

Problem
Find two indices such that nums[i] + nums[j] = target.

Core Idea
Use a HashMap to store value → index.

Approach

Traverse array

For each number x, check if target - x exists in map

If yes → answer found

Else → store x in map

Why it works
HashMap gives O(1) lookup.

Time / Space

Time: O(n)

Space: O(n)

Interview Pattern
👉 “Find pair / complement → HashMap”

2️⃣ Add Two Numbers (Medium)

Problem
Two numbers stored in reverse order as linked lists → return sum as linked list.

Core Idea
Simulate manual addition with carry.

Approach

Traverse both lists

sum = l1.val + l2.val + carry

Store sum % 10, update carry = sum / 10

Continue till lists & carry end

Edge Case
Carry remains after last node → add new node.

Time / Space

Time: O(max(m, n))

Space: O(max(m, n))

Interview Pattern
👉 “Linked list math → carry handling”

3️⃣ Longest Substring Without Repeating Characters (Medium)

Problem
Find longest substring with unique characters.

Core Idea
Sliding Window + HashSet / HashMap

Approach

Two pointers: left, right

Expand right

If duplicate → move left until unique

Track max length

Why sliding window?
Window always contains valid substring.

Time / Space

Time: O(n)

Space: O(n)

Interview Pattern
👉 “Substring + no repeat → Sliding Window”

4️⃣ Median of Two Sorted Arrays (Hard)

Problem
Find median of two sorted arrays in O(log(m+n)).

Core Idea
Binary Search on smaller array to find correct partition.

Key Condition

LeftMaxA ≤ RightMinB
LeftMaxB ≤ RightMinA


Approach (High level)

Binary search on smaller array

Partition both arrays so left half = right half

Compute median from boundary elements

Why this is hard
You’re not merging — you’re partitioning.

Time / Space

Time: O(log(min(m,n)))

Space: O(1)

Interview Tip
👉 Explain intuition first, code second.

5️⃣ Container With Most Water (Medium)

Problem
Find two lines that hold max water.

Core Idea
Two Pointers (Greedy)

Approach

Start with left = 0, right = n-1

Area = min(height[left], height[right]) * (right-left)

Move pointer with smaller height

Why move smaller height?
Larger height can’t increase area if width decreases.

Time / Space

Time: O(n)

Space: O(1)

Interview Pattern
👉 “Max/min with distance → Two pointers”

6️⃣ Longest Common Prefix (Easy)

Problem
Find common prefix among strings.

Core Idea
Compare characters column-wise.

Approach

Take first string as reference

For each character index:

Check all strings

If mismatch → stop

Alternative
Sort strings → compare first & last only.

Time / Space

Time: O(n * m)

Space: O(1)

Interview Pattern
👉 “Prefix/suffix → vertical scanning”

7️⃣ Best Time to Buy and Sell Stock (Easy)

Problem
Max profit with one transaction.

Core Idea
Track minimum price so far.

Approach

Maintain minPrice

For each price:

profit = price - minPrice

update maxProfit

Why it works
You always buy at lowest before sell.

Time / Space

Time: O(n)

Space: O(1)

Interview Pattern
👉 “Max difference → track min so far”
