# LeetCode Coding Patterns: How Many You Actually Need, the Best Free Lists, and When AlgoMonster's $189 Lifetime Plan Is Worth It

Most people searching for LeetCode coding patterns don't need another 3,000-problem grind. Out of thousands of algorithmic problems, almost all of them boil down to roughly 15 core patterns, and free lists that rank and catalog those patterns already exist. The real bottleneck shows up later: you recognize a problem is "some kind of two pointer," then spend ten minutes fumbling for the exact template while your 45-minute clock runs. This article covers the ranked pattern list, a feature-to-pattern cheat sheet, real company frequency data, an honest review of the free resources, and the one case where paying for a structured system (AlgoMonster, lifetime plan currently $189, verified on their offer page) saves you more time than it costs.

> **TL;DR:** Start with a free pattern list, drill the top 10–15 patterns until they're automatic, and skip paid courses if you already write clean code under pressure. If you keep losing time at the "which pattern is this?" step, AlgoMonster's flowchart-plus-template system is built for exactly that, and the lifetime plan is $189 (marked down from $378, code `LEARNPATTERNS` takes another 10% off at checkout). 👉 [see the lifetime plan at $189 and the LEARNPATTERNS code](https://algo.monster/special-offer?fpr=li69)

## AlgoMonster plans at a glance

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | The Flowchart; templates, company-specific OAs, and most lessons locked | $0 | Free forever | [try the free tier and Flowchart](https://algo.monster?fpr=li69) |
| Annual | Full Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, AI courses, Discord | Reported at $297 list in June 2024, with sale prices as low as $89 that year; current price shows at checkout | Yearly | [check the current annual price](https://algo.monster/subscribe?fpr=li69) |
| Lifetime | Everything in the Annual Plan, plus lifetime updates to all included Pro courses | **$189** (down from $378), code `LEARNPATTERNS` for an extra 10% | One-time | [get the lifetime plan at $189](https://algo.monster/special-offer?fpr=li69) |

One caveat on the annual row: AlgoMonster runs frequent sales and I could not verify this month's annual price, so treat the $297/$89 figures as historical community reports, not current quotes. Specialized courses built with external partners, like Quant SWE Interview Prep, are sold separately from Pro.

## Why the pattern approach won

Top-tier engineers rarely solve coding interview problems from scratch. They map the problem onto a mental library of foundational archetypes, and that library is small: depending on how you slice things, guides count anywhere from 14 to 41 patterns, with the 14–15 versions being the consensus core. Learning 15 shapes and their recognition signals beats blind-grinding a random 500 problems, because every hour goes into transferable templates instead of one-off solutions.

The trade-off is honest: pattern knowledge alone doesn't pass interviews. Most loops are decided on the first problem, speed and clean code beat a late correct answer, and follow-up questions exist specifically to catch memorized solutions. Patterns get you to a correct approach fast; you still have to implement it well.

## The 41-pattern list, ranked by how often it actually shows up

A recent community guide sorts 41 patterns from most to least frequent, with 20 curated problems each (820 total). The author's own advice is blunt: "Don't grind all 820. That's a waste of your time. Drill the first 10-15 patterns until you don't have to think."

The top 15, in order:

1. Hash Map / Hash Set
2. Sliding Window
3. Two Pointers
4. Binary Search
5. Prefix Sum
6. String Manipulation / Parsing
7. String Matching / Pattern Search
8. Stack
9. Monotonic Stack / Queue
10. Queue / Deque
11. Tree DFS
12. Tree BFS
13. Dynamic Programming (1D)
14. Recursion / Divide and Conquer
15. Backtracking / Subsets / Combinations / Permutations

Below that: Graph DFS/BFS, Matrix/Grid Traversal, Heap, Intervals, Greedy, DP-2D, Sorting, Fast & Slow Pointers, Linked List Reversal, BST, Bit Manipulation, Knapsack DP, Design, Topological Sort, Union-Find, Trie, Cyclic Sort, and more, down to Segment Tree and Fenwick Tree, which the guide notes "almost nobody asks them."

## The cheat sheet: from problem features to pattern

The single most useful free resource for the recognition step is a decision list attached to a long-running curated question repo. Reproduced as written:


If input array is sorted → Binary search / Two pointers
If asked for all permutations/subsets → Backtracking
If given a tree or graph → DFS + BFS
If given a linked list → Two pointers
If recursion is banned → Stack
If must solve in-place → Swap corresponding values
If asked for maximum/minimum subarray/subset/options → Dynamic programming
If asked for top/least K items → Heap
If asked for common strings → Map + Trie
Else → Map/Set for O(1) time & O(n) space,
       or sort for O(n log n) time and O(1) space


This covers the obvious cases. The hard part in real interviews is that problems rarely announce "I am a sliding window." That gap is where paid tools compete, and I'll come back to it.

## Four patterns worth drilling until your hands know them

**Sliding Window.** The signal is any request for a contiguous subarray or substring under a constraint: "longest subarray with sum ≤ K," "shortest substring containing all characters." Expand the right pointer until the constraint breaks, shrink the left until it's valid again, and the whole array gets processed in O(N). Work the progression from Best Time to Buy and Sell Stock and Longest Substring Without Repeating Characters up to Minimum Window Substring and Sliding Window Maximum (both Hard). If the Hard versions feel routine, this pattern is done.

**Modified Binary Search.** Binary search is not just for sorted arrays. If you can define a Boolean condition that flips from False to True at some pivot, binary search locates that pivot in O(log N). Koko Eating Bananas is the classic example: the condition is "can Koko finish at speed X?" Use `middle = start + (end - start) / 2` to avoid integer overflow. Rotated arrays (LC 33, 153) follow the same idea.

**Top K Elements.** For K largest, smallest, or most frequent items in a large dataset, skip the full sort. Keep a Min-Heap of size K for the K largest, pop when it overflows, and you land at O(N log K) instead of O(N log N). LeetCode 215, 347, and 973 are the standard three.

**Fast & Slow Pointers.** One pointer moves 1 step, the other 2. If a cycle exists in a linked list or cyclic sequence, they must collide, which gives you cycle detection, the middle node, and even duplicate finding (LC 287) in O(1) space. Problems: 141, 142, 234, 287.

## Which companies actually ask which patterns

A LeetCode Discuss post organizes 130 popular questions into the 14 core patterns with per-company frequency counts. The collection methodology isn't documented, so treat these as community statistics rather than official data, but the shape is consistent with what candidates report:

- One high-frequency Sliding Window problem: Amazon 58, Microsoft 30, Bloomberg 22, Facebook 20, Google 19
- Merge Intervals problems: Facebook 87, Amazon 57, Google 31, Apple 22
- A Modified Binary Search group: Amazon 27, Facebook 22, Microsoft 22, LinkedIn 21
- Trapping Rain Water (Two Pointers): Amazon 51, Goldman Sachs 44
- In the "other techniques" bucket, single problems reach Amazon 108 and 115

Two takeaways. First, if you're interviewing at Amazon or Meta, the top half of the ranked list is essentially your syllabus. Second, frequency varies wildly by pattern and by company, so a generic 75-question list serves big-tech aspirants better than it serves someone targeting, say, fintech shops that lean on intervals and heap questions.

## The free resources, honestly assessed

Three free options cover the content side well:

- **The 41-pattern GitHub guide** ranks patterns by real interview frequency and orders problems Easy to Hard inside each pattern. Its weakness is exactly what its author admits: 820 problems is far too many, and there's no mechanism to check whether a pattern actually stuck.
- **Sean Prashad's pattern list**, built from Grokking the Coding Interview and Blind 75, has checkboxes and company tags (as of May 2021 for the company data). It's a solid drill list, but the pattern explanations are thin and the company data is dated.
- **The two LeetCode Discuss posts** (the 14-patterns study guide and the 130-question company-frequency version) give good explanations and, in the second case, the frequency table above. Neither offers practice structure.

What none of them provide: a fast path from "here's a new problem" to "here's the template I write," with feedback on whether you got there correctly. If you have the discipline to self-grade against editorial solutions and the time to build your own template library, that's genuinely enough, and you should not pay for anything.

## What AlgoMonster adds, and for whom

AlgoMonster's pitch matches the pattern-learning thesis directly: 300 curated problems, roughly 48 reusable code templates, and the AlgoMonster Flowchart, a decision map that takes an arbitrary problem statement and points to the pattern it needs. The paid content also includes a Foundation course for rusty fundamentals, Speedrun drills for quick pattern-recall checks, a Low-Level Design course for non-algorithm rounds, newer AI-era material (LLM Fundamentals, Agentic Workflows, AI Coding Interview practice), an AI teaching assistant, and a Discord community.

The free tier is real but limited. Per a 2024 Reddit thread, the Flowchart is free while the templates, company-specific OAs, and most lessons sit behind the paywall, so you can test the core mechanic before spending anything.

On price, the current verified offer is the lifetime plan at **$189, down from a listed $378**, with the code `LEARNPATTERNS` taking an additional 10% at checkout, which brings it to about $170. Against the June 2024 reported annual list of $297, the lifetime plan pays for itself in under a year even before sale discounts, assuming you'll prep across more than one hiring cycle. If you only need one focused month before a single interview, a sale-priced annual plan may be the cheaper tool, so check the live annual price before deciding. 👉 [compare the annual and lifetime plans on the subscribe page](https://algo.monster/subscribe?fpr=li69)

Reddit feedback on the product is mostly positive on the specifics that matter here. Users repeatedly call out the templates and flowchart as the thing that made recursion, BFS, DFS, and memoization click, and one common workflow is using it as a textbook, then drilling the same topic on LeetCode. The critical minority prefers free sheet-style resources plus LLMs, and one commenter flagged a supposedly incorrect example for one problem, which is worth knowing: spot-check anything that looks mathematically off rather than trusting any single course blindly. I couldn't find a public refund policy in the material I verified, so if that matters to you, confirm the terms on the checkout page before paying. 👉 [browse the Flowchart and template library on the special-offer page](https://algo.monster/special-offer?fpr=li69)

**Who should skip it:** anyone who already converts problem statements to patterns in under two minutes, self-described LeetCode regulars with their own notes, and people on a strict budget with months of runway, since the free lists plus discipline genuinely cover the content.

## FAQ

**How many LeetCode coding patterns do I actually need?** The consensus core is 14–15; community guides count 14 to 41 depending on how finely they split variants like monotonic stacks. Practically, the top 10–15 in the ranked list above cover the large majority of what gets asked.

**Do I have to grind all 820 problems in the big free list?** No. The list's own author says grinding all of it is a waste of time. Drill 15–20 problems per pattern for the top patterns, and only descend into the tail if a target company's tagged questions demand it.

**Is a free pattern list enough, or do I need a paid course?** For content, free lists are sufficient; they contain the same patterns and often the same problems. A paid course buys structure, templates, and feedback. If you consistently know the topic but stall on execution, that's the purchase case.

**Is the lifetime plan worth it over annual?** At $189 one-time with the extra 10% code, versus an annual plan that has listed at $297, lifetime wins if you'll prep across two or more cycles or want ongoing access to the AI-era course additions. Single-interview deadlines favor whatever the current annual sale price is.

## The decision, compressed

If you have months of runway and enjoy self-directed study, take the free 41-pattern list, work the top 15 patterns to automaticity using the cheat sheet, and pay nothing. If your interview is close, or you keep burning the first ten minutes of every problem deciding which pattern applies, a flowchart-and-template system shortens exactly that step, and the lifetime plan is currently the better value of the two paid options. Either way, confirm the annual price and refund terms at checkout before you commit. 👉 [start with the $189 lifetime plan (LEARNPATTERNS takes another 10% off)](https://algo.monster/special-offer?fpr=li69)
