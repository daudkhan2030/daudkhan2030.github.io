---
title: "🌸 LeetCode Problem 242: Valid Anagram — HashMap বনাম Vector"
date: 2026-12-28
layout: single
categories:
  - algorithms
tags:
  - leetcode
  - hashmap
---

দুটো string `s` আর `t` দেওয়া আছে। একই অক্ষরগুলো একই সংখ্যায় থাকলে `true`।

যেমন `"cat"` আর `"act"` → `true`, `"rat"` আর `"car"` → `false`।

---

## 💡 Intuition

ক্রম গুরুত্বপূর্ণ নয়, শুধু **কোন অক্ষর কতবার** আছে সেটা মিলতে হবে। তাই গুনতে হবে।

---

## 1️⃣ HashMap দিয়ে

```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) {
            return false;
        }

        unordered_map<char, int> countS;
        unordered_map<char, int> countT;
        for (size_t i = 0; i < s.length(); i++) {
            countS[s[i]]++;
            countT[t[i]]++;
        }
        return countS == countT;
    }
};
```

`countS['c']` প্রথমবার ডাকলে `'c'` নেই, তাই map নিজেই `0` দিয়ে entry বানায়। তারপর `++` সেটাকে `1` করে।

| i | অক্ষর | আগে | পরে |
|---|---|---|---|
| 0 | c | খালি | c:1 |
| 1 | a | c:1 | c:1, a:1 |
| 2 | t | c:1, a:1 | c:1, a:1, t:1 |

---

## 2️⃣ Vector দিয়ে

শুধু ছোট হাতের ইংরেজি অক্ষর থাকলে 26টা ঘরই যথেষ্ট।

```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) {
            return false;
        }

        vector<int> count(26, 0);
        for (size_t i = 0; i < s.length(); i++) {
            count[s[i] - 'a']++;
            count[t[i] - 'a']--;
        }

        for (int c : count) {
            if (c != 0) {
                return false;
            }
        }
        return true;
    }
};
```

`s[i] - 'a'` অক্ষরকে index বানায়: `'a'` → 0, `'c'` → 2, `'t'` → 19।

`"cat"` আর `"act"`-এর জন্য:

| i | s | t | বদল হওয়া ঘর |
|---|---|---|---|
| 0 | c | a | `count[2] = 1`, `count[0] = -1` |
| 1 | a | c | `count[0] = 0`, `count[2] = 0` |
| 2 | t | t | `count[19]` 1 হয়ে আবার 0 |

শেষে সব 0, তাই anagram।

⚠️ `vector<int> count(26, 0)` মানে **26টা ঘর**, প্রতিটার value 0।

---

## ⏱️ Complexity

| | Time | Extra space |
|---|---|---|
| HashMap | গড়ে O(n) | O(k), k = আলাদা অক্ষরের সংখ্যা |
| Vector | O(n) | O(1), সবসময় 26টা ঘর |

👉 অক্ষর সীমিত হলে vector সহজ আর সাধারণত দ্রুত। Unicode-এর মতো বড় character set হলে map লাগবে।
