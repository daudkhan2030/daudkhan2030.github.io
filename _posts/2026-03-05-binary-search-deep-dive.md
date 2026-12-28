---
title: "Binary Search — Edge Cases and Complexity"
date: 2026-03-05
layout: single
categories:
  - algorithms
tags:
  - binary-search
  - time-complexity
  - cs-fundamentals
---

Dictionary-তে **P** খুঁজছেন। মাঝখানে খুলে পেলেন **M**। P পরে আসে, তাই A থেকে M পুরোটা বাদ।

এটাই binary search: প্রতি ধাপে অর্ধেক data বাদ।

⚠️ শর্ত একটাই: data **sorted** থাকতে হবে। না থাকলে উত্তর ভুল হতে পারে।

---

## 1. Code

```cpp
int binarySearch(const vector<int>& nums, int target)
{
    int left = 0;
    int right = static_cast<int>(nums.size()) - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            return mid;
        }
        if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}
```

A–Z-এর মধ্যে P খুঁজলে এই code দেখে `M → T → P`, মাত্র 3 ধাপ। Linear search-এ লাগে 16 ধাপ।

---

## 2. কত ধাপ লাগে?

| Data | Linear (সর্বোচ্চ) | Binary (সর্বোচ্চ) |
|---|---|---|
| 26 | 26 | 5 |
| 1,000,000 | 1,000,000 | 20 |

কারণ 2²⁰ ≈ 10 লাখ। Data দ্বিগুণ হলে মাত্র **একটা** ধাপ বাড়ে।

---

## 3. Edge case

**খালি array:** `right = -1`, তাই loop চলে না, `-1` ফেরত আসে।

**একটাই element:** `left <= right` না লিখে `left < right` লিখলে সেটা কখনো দেখা হয় না।

**Overflow:** `(left + right) / 2` খুব বড় array-তে `int`-এর সীমা ছাড়াতে পারে। `left + (right - left) / 2` নিরাপদ।

**Infinite loop:** `mid + 1` আর `mid - 1` না দিয়ে শুধু `mid` দিলে এই version আটকে যেতে পারে।

**একই value কয়েকবার:** `[1, 2, 2, 2, 3]`-এ `2` খুঁজলে ওপরের code দেয় index 2, প্রথমটা (index 1) নয়।

প্রথমটা চাইলে:

```cpp
int firstPosition(const vector<int>& nums, int target)
{
    int left = 0;
    int right = static_cast<int>(nums.size());

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    return (left < static_cast<int>(nums.size()) && nums[left] == target) ? left : -1;
}
```

C++-এ এর জন্য `std::lower_bound` আছে।

---

## 4. Big O: ছোট থেকে বড়

| Big O | নাম | উদাহরণ |
|---|---|---|
| O(1) | Constant | Array index |
| O(log n) | Logarithmic | **Binary search** |
| O(√n) | Square root | √n পর্যন্ত ভাগ করে prime যাচাই |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | দুটো nested loop |
| O(n³) | Cubic | সাধারণ matrix multiplication |
| O(2ⁿ) | Exponential | সব subset বের করা |
| O(n!) | Factorial | সব permutation বের করা |

---

## 5. কখন ব্যবহার করব না?

- Data sorted নয়, আর মাত্র একবার খুঁজতে হবে। Sort করতেই O(n log n) লাগে।
- Linked list, কারণ মাঝখানে সরাসরি যাওয়া যায় না।

⚠️ Binary **search** আর binary **tree** এক জিনিস নয়। "প্রতি node-এর সর্বোচ্চ দুটো child" নিয়মটা binary tree-র।
