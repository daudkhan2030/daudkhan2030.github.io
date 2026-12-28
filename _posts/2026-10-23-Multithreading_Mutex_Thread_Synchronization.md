---
title: "C++ Multithreading: Mutex, Condition Variables & Thread Synchronization"
date: 2026-10-23
layout: single
categories: 
  - engineering
tags:
  - Multithread
  - Concurrency
  - Synchronization
---

# C++ Multithreading: Mutex, Condition Variables & Thread Synchronization

A practical learning guide based on shared-data protection, condition-variable waiting, and a download-progress simulation.

**Language:** C++11 and later  
**Focus:** Thread synchronization, mutex ownership, predicate-based waiting, lost wakeups, and concurrent execution.

## Learning objectives

এই guide-এর মাধ্যমে আমি বুঝতে চাই এবং ভবিষ্যতে reference হিসেবে ব্যবহার করতে চাই:

- একাধিক thread কীভাবে একই shared data ব্যবহার করে।
- `std::mutex`, `std::lock_guard` এবং `std::unique_lock`-এর পার্থক্য।
- `std::condition_variable` কীভাবে একটি thread-কে অপেক্ষা করায় এবং অন্য thread-এর notification-এর পরে জাগায়।
- কেন শুধু notification-এর ওপর নির্ভর করলে `lost wakeup` সমস্যা হতে পারে।
- একটি download simulation-এ Fetcher, Progress এবং Processor thread কীভাবে synchronize করে।
- কীভাবে blocking, race condition এবং completion-related synchronization সমস্যা বিশ্লেষণ করতে হয়।

---

# Page 1 — Threads, Shared Data and Mutex

## 1. Why do we need synchronization?

ধরা যাক, একটি program-এ দুটি thread আছে:

- **Writer thread:** একটি shared string পরিবর্তন করে।
- **Reader thread:** সেই string-এর বর্তমান value পড়ে।

```cpp
#include <iostream>
#include <thread>
#include <string>

std::string sdata = "Empty";

void writer()
{
    sdata = "Populated";
}

void reader()
{
    std::cout << sdata << '\n';
}

int main()
{
    std::thread write(writer);
    std::thread read(reader);

    write.join();
    read.join();
}
```

এখানে দুটি thread একই `sdata` access করছে। Writer যদি string পরিবর্তন করার সময় Reader সেটি পড়ে, তাহলে unsynchronized conflicting access ঘটতে পারে।

C++-এ এমন conflicting access-এর মধ্যে অন্তত একটি write থাকলে এবং সেগুলো properly synchronized না হলে **data race** হতে পারে। Data race হলে program-এর behavior undefined।

Reader `"Empty"` নাকি `"Populated"` দেখবে, সেটি নিশ্চিত নয়। আরও গুরুত্বপূর্ণ, এই code-এ concurrent read/write নিরাপদ নয়।

## 2. Protecting shared data with `std::mutex`

Mutex হলো mutual exclusion mechanism। একই mutex ব্যবহার করে critical section-এ একবারে একটি thread-কে প্রবেশ করতে দেওয়া যায়।

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <string>

std::string sdata = "Empty";
std::mutex data_mutex;

void writer()
{
    std::lock_guard<std::mutex> lock(data_mutex);
    sdata = "Populated";
}

void reader()
{
    std::lock_guard<std::mutex> lock(data_mutex);
    std::cout << sdata << '\n';
}

int main()
{
    std::thread write(writer);
    std::thread read(reader);

    write.join();
    read.join();
}
```

### Execution flow

1. Writer `data_mutex` lock করার চেষ্টা করে।
2. Mutex পেলে Writer `sdata` পরিবর্তন করে।
3. `lock_guard`-এর scope শেষ হলে mutex স্বয়ংক্রিয়ভাবে unlock হয়।
4. Reader mutex পেলে shared string পড়ে।

Reader আগে mutex পেলে `"Empty"` পড়তে পারে। Writer আগে পেলে `"Populated"` পড়তে পারে। কিন্তু mutex ব্যবহারের কারণে concurrent read/write-এর data race এড়ানো হয়।

**Important:** Mutex access নিরাপদ করে; এটি নিজে থেকে নির্দিষ্ট execution order নিশ্চিত করে না।

## 3. What is a critical section?

Critical section হলো code-এর সেই অংশ যেখানে shared state access বা modify করা হয় এবং যেখানে synchronization প্রয়োজন।

```cpp
{
    std::lock_guard<std::mutex> lock(data_mutex);

    sdata = "Populated";
}
```

এখানে `sdata`-এর write operation-টি critical section-এর মধ্যে আছে।

Mutex-এর scope যতটুকু প্রয়োজন ততটুকু রাখা ভালো। অপ্রয়োজনীয়ভাবে দীর্ঘ সময় lock ধরে রাখলে অন্য thread-কে অপেক্ষা করতে হতে পারে।

## 4. `lock_guard` vs `unique_lock`

### `std::lock_guard`

```cpp
{
    std::lock_guard<std::mutex> lock(data_mutex);

    sdata = "Populated";
}

// Mutex automatically unlocks here.
```

- Scope-এর শুরুতে mutex lock করে।
- Scope শেষ হলে automatically unlock করে।
- সাধারণ critical section-এর জন্য উপযোগী।
- নিজে থেকে manual unlock/relock করার সুবিধা দেয় না।

### `std::unique_lock`

```cpp
std::unique_lock<std::mutex> lock(data_mutex);

sdata = "Populated";

lock.unlock();

// Other work can happen without holding data_mutex.
```

- Mutex ownership পরিচালনা করে।
- প্রয়োজন হলে `unlock()` এবং পরে `lock()` করা যায়।
- `condition_variable::wait()`-এর সঙ্গে ব্যবহার করা যায়।
- Scope শেষ হওয়ার সময় lock-এর ownership থাকলে automatically unlock করে।

### কখন কোনটি ব্যবহার করব?

| Requirement | Suitable mechanism |
|---|---|
| সাধারণ critical section | `std::lock_guard` |
| Condition-variable waiting | `std::unique_lock` |
| Critical section-এর মাঝখানে manual unlock/relock | `std::unique_lock` |

## 5. Scope and RAII

C++-এ RAII (Resource Acquisition Is Initialization) অনুযায়ী কোনো resource-এর lifetime একটি object-এর lifetime-এর সঙ্গে যুক্ত রাখা হয়।

```cpp
{
    std::lock_guard<std::mutex> lock(data_mutex);

    // Critical section
}

// lock destructor runs; mutex is released.
```

এখানে mutex unlock করার জন্য আলাদা করে `unlock()` লেখার প্রয়োজন নেই।

কিন্তু নিচের code-এ:

```cpp
std::unique_lock<std::mutex> lock(data_mutex);

lock.unlock();

// Mutex is already unlocked.
```

`unique_lock` object-এর scope তখনও শেষ হয়নি। তবে mutex ownership ছেড়ে দেওয়া হয়েছে।

**Key takeaway:** Object-এর scope এবং mutex-এর locked state সম্পর্কিত হলেও এক জিনিস নয়।

---

# Page 2 — Condition Variables, Predicates and Lost Wakeups

## 1. What is a condition variable?

একটি thread-এর কাজ যদি অন্য thread-এর কোনো state পরিবর্তনের ওপর নির্ভর করে, তাহলে সেটিকে বারবার state পরীক্ষা করানোর পরিবর্তে অপেক্ষা করানো যায়।

`std::condition_variable` এই synchronization pattern-এর জন্য ব্যবহৃত হয়।

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <string>

std::string sdata = "Empty";
std::mutex mut;
std::condition_variable cond_var;

void reader()
{
    std::unique_lock<std::mutex> lock(mut);

    cond_var.wait(lock);

    std::cout << sdata << '\n';
}

void writer()
{
    {
        std::lock_guard<std::mutex> lock(mut);
        sdata = "Populated";
    }

    cond_var.notify_one();
}
```

এই উদাহরণটি notification-এর basic mechanism দেখায়। তবে predicate ছাড়া `wait()` ব্যবহার করলে lost wakeup এবং spurious wakeup-এর সমস্যা থেকে যায়।

## 2. How does `wait()` work?

```cpp
std::unique_lock<std::mutex> lock(mut);

cond_var.wait(lock);
```

`wait()`-এর কার্যক্রম:

1. Caller-এর কাছে mutex lock থাকতে হবে।
2. `wait()` atomically mutex release করে এবং condition variable-এ অপেক্ষা শুরু করে।
3. Notification বা spurious wakeup-এর পরে thread আবার mutex lock করার চেষ্টা করে।
4. Mutex পুনরায় lock হওয়ার পরে `wait()` return করে।

এখানে atomic unlock-and-wait transition গুরুত্বপূর্ণ। এটি mutex release করা এবং wait-এ প্রবেশ করার মাঝখানে notification হারিয়ে যাওয়ার একটি সম্ভাব্য race এড়াতে সাহায্য করে। কিন্তু condition variable notification নিজে থেকে জমা রাখে না।

## 3. Lost wakeup

ধরা যাক, Writer Reader-এর অপেক্ষা শুরু করার আগেই notification পাঠিয়ে দিয়েছে।

```cpp
cond_var.notify_one();
```

তারপর Reader চালাল:

```cpp
cond_var.wait(lock);
```

Reader notification-এর জন্য অপেক্ষা করবে, কিন্তু আগের notification নতুন waiter-এর জন্য সংরক্ষিত নেই।

যদি আর কোনো notification না আসে, Reader অনির্দিষ্টকাল blocked থাকতে পারে।

এটিই lost wakeup-এর একটি সাধারণ উদাহরণ।

## 4. Why use a predicate?

একটি shared state flag ব্যবহার করা যায়:

```cpp
bool condition = false;
```

Reader:

```cpp
std::unique_lock<std::mutex> lock(mut);

cond_var.wait(lock, [] {
    return condition;
});
```

Writer:

```cpp
{
    std::lock_guard<std::mutex> lock(mut);

    condition = true;
}

cond_var.notify_one();
```

এখানে `condition`-কে একই mutex দিয়ে protect করা হচ্ছে।

Predicate-সহ `wait()` conceptually নিচের loop-এর সমতুল্য:

```cpp
while (!condition)
{
    cond_var.wait(lock);
}
```

### কেন এটি কাজ করে?

**Case A — Writer আগে কাজ শেষ করেছে**

Reader mutex পাওয়ার পরে predicate পরীক্ষা করে `condition == true` পায়। তাই সে আর wait করে না।

**Case B — Reader আগে অপেক্ষা করেছে**

Reader `condition == false` পেলে mutex release করে অপেক্ষা করে। Writer flag-টি `true` করে notification পাঠায়। Reader জেগে mutex পুনরায় lock করে predicate পরীক্ষা করে।

**Case C — Spurious wakeup**

কোনো notification ছাড়াই `wait()` return করতে পারে। Predicate তখনও `false` হলে thread আবার wait করবে।

এখানে predicate-ই প্রকৃত state পরীক্ষা করে। Notification কেবল thread-কে আবার state পরীক্ষা করার সুযোগ দেয়।

## 5. Mutex and predicate must work together

নিচের দুটি operation একই mutex-এর critical section-এ থাকা গুরুত্বপূর্ণ:

```cpp
condition = true;
```

```cpp
cond_var.wait(lock, [] {
    return condition;
});
```

যখন Writer flag update করে এবং Reader flag পরীক্ষা করে একই mutex ব্যবহার করে, তখন তাদের state access properly synchronized হয়।

একইভাবে, Reader-এর shared data read এবং state reset-ও সেই data-কে protect করা mutex-এর অধীনে হওয়া উচিত।

## 6. `notify_one()` vs `notify_all()`

```cpp
cond_var.notify_one();
```

একজন waiting thread-কে জাগানোর চেষ্টা করে।

```cpp
cond_var.notify_all();
```

সব waiting thread-কে জাগানোর চেষ্টা করে।

তবে `notify_all()` মানে সব thread একই সময়ে mutex পাবে না। তারা mutex পাওয়ার জন্য প্রতিযোগিতা করবে এবং প্রত্যেকে নিজের predicate পরীক্ষা করবে।

যদি সব Reader একই shared state-এর জন্য অপেক্ষা করে এবং সবার কাজ করার প্রয়োজন হয়, তাহলে `notify_all()` উপযুক্ত হতে পারে।

## 7. What is polling?

Polling হলো বারবার state পরীক্ষা করা।

```cpp
while (!condition)
{
    // Repeatedly check the state.
}
```

এই loop busy-waiting-এর একটি উদাহরণ। Condition দীর্ঘ সময় false থাকলে এটি CPU resource ব্যবহার করতে পারে।

অন্যদিকে:

```cpp
cond_var.wait(lock, [] {
    return condition;
});
```

এখানে thread predicate true না হওয়া পর্যন্ত সাধারণত blocked থাকে।

তবে timeout-based waiting-এ timeout শেষে আবার পরীক্ষা করা হয়:

```cpp
cond_var.wait_for(lock, 10ms, [] {
    return condition;
});
```

তাই `while(true)` থাকা মানেই পুরো program busy-polling করছে, এমন নয়। Loop-এর ভেতরে blocking wait থাকলে thread ঘুমিয়ে থাকতে পারে।

**Key takeaway:** Notification এবং state আলাদা বিষয়। Predicate-based waiting shared state-কে সত্যিকারের synchronization condition হিসেবে ব্যবহার করে।

---

# Page 3 — Download Progress Simulation

## 1. The scenario

এই program-এ তিনটি thread রয়েছে:

| Thread | Responsibility |
|---|---|
| Fetcher | Data block তৈরি করে shared string-এ যোগ করে |
| Progress | কত bytes জমা হয়েছে তা দেখায় |
| Processor | Download শেষ হলে সম্পূর্ণ data process করে |

Shared data:

```cpp
std::string sdata;
```

দুটি state flag:

```cpp
bool update_progress = false;
bool completed = false;
```

এখানে `update_progress` বোঝায় progress information নতুন করে পড়ার প্রয়োজন আছে কি না। `completed` বোঝায় download শেষ হয়েছে কি না।

## 2. Fetcher thread

```cpp
void fetch_data()
{
    for (int i = 0; i < 5; ++i)
    {
        std::this_thread::sleep_for(2s);

        std::unique_lock<std::mutex> lock(data_mutex);

        sdata += "Block" + std::to_string(i + 1);
        update_progress = true;

        lock.unlock();
        data_cv.notify_all();
    }
}
```

প্রতি iteration-এ:

1. Fetcher দুই সেকেন্ড অপেক্ষা করে।
2. `data_mutex` lock করে।
3. Shared string-এ একটি block যোগ করে।
4. `update_progress = true` করে।
5. Mutex unlock করে।
6. `data_cv.notify_all()` পাঠায়।

এই loop পাঁচটি block যোগ করে।

## 3. Progress thread

```cpp
while (true)
{
    std::unique_lock<std::mutex> data_lck(data_mutex);

    data_cv.wait(data_lck, [] {
        return update_progress;
    });

    std::size_t len = sdata.size();

    update_progress = false;

    data_lck.unlock();

    std::cout << "Received " << len
              << " bytes so far\n";
}
```

এই simplified fragment শুধু progress update দেখায়; এটি completion handling অন্তর্ভুক্ত করে না।

### প্রতিটি iteration-এ কী ঘটে?

**Step 1:** Progress thread `data_mutex` lock করার চেষ্টা করে।

**Step 2:** Mutex পাওয়ার পরে `update_progress` পরীক্ষা করে।

**Step 3:** Flag false হলে `wait()` mutex release করে এবং অপেক্ষা করে।

**Step 4:** Flag true হলে `wait()` return করে এবং mutex locked থাকে।

**Step 5:** Progress thread `sdata.size()` পড়ে।

**Step 6:** `update_progress = false` করে।

**Step 7:** Mutex unlock করে এবং progress print করে।

এই loop পাঁচবার চলতেই হবে—এমন নিশ্চয়তা নেই। কারণ `update_progress` একটি Boolean flag; এটি প্রতিটি block-এর জন্য আলাদা event queue নয়।

যদি Fetcher দ্রুত একাধিক block যোগ করে, তাহলে Progress thread একবার জেগে একাধিক block-এর cumulative size পড়তে পারে।

## 4. Completion handling: an important design issue

Original design-এ Progress thread-এর data wait এবং completion wait আলাদা:

```cpp
data_cv.wait(data_lck, [] {
    return update_progress;
});
```

তারপর:

```cpp
completed_cv.wait_for(compl_lck, 10ms, [] {
    return completed;
});
```

এখানে একটি সমস্যা আছে।

যদি Progress thread নতুন data-এর জন্য `data_cv`-তে blocked থাকে এবং Fetcher শুধু `completed_cv.notify_all()` পাঠায়, তাহলে completion notification Progress thread-কে `data_cv` থেকে জাগাবে না।

ফলে download শেষ হলেও Progress thread blocked থাকতে পারে।

এই কারণেই completion state-কে data-wait predicate-এ অন্তর্ভুক্ত করা একটি গুরুত্বপূর্ণ design improvement।

## 5. A corrected synchronization design

নিচের version-এ shared state-এর জন্য একটি mutex এবং একটি condition variable ব্যবহার করা হয়েছে। এতে data update এবং completion—দুটিই একই waiting predicate-এর মাধ্যমে handle করা যায়।

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <chrono>
#include <string>

using namespace std::chrono_literals;

std::string sdata;

bool update_progress = false;
bool completed = false;

std::mutex data_mutex;
std::condition_variable data_cv;

void fetch_data()
{
    for (int i = 0; i < 5; ++i)
    {
        std::this_thread::sleep_for(2s);

        {
            std::lock_guard<std::mutex> lock(data_mutex);

            sdata += "Block" + std::to_string(i + 1);
            update_progress = true;
        }

        data_cv.notify_all();
    }

    {
        std::lock_guard<std::mutex> lock(data_mutex);
        completed = true;
    }

    data_cv.notify_all();
}

void progress_bar()
{
    while (true)
    {
        std::size_t len = 0;
        bool finished = false;

        {
            std::unique_lock<std::mutex> lock(data_mutex);

            data_cv.wait(lock, [] {
                return update_progress || completed;
            });

            if (update_progress)
            {
                len = sdata.size();
                update_progress = false;
            }

            finished = completed;
        }

        if (len > 0)
        {
            std::cout << "Received "
                      << len << " bytes so far\n";
        }

        if (finished)
        {
            std::cout << "Progress bar thread has ended\n";
            break;
        }
    }
}

void process_data()
{
    std::unique_lock<std::mutex> lock(data_mutex);

    data_cv.wait(lock, [] {
        return completed;
    });

    std::cout << "Processing sdata: "
              << sdata << '\n';
}

int main()
{
    std::thread fetcher(fetch_data);
    std::thread prog(progress_bar);
    std::thread processor(process_data);

    fetcher.join();
    prog.join();
    processor.join();
}
```

### Why this version handles completion more safely

Fetcher data update করার সময় `data_mutex` lock করে এবং update-এর পরে notification পাঠায়।

Download শেষ হলে Fetcher `completed = true` করে একই mutex-এর অধীনে, তারপর একই `data_cv`-তে notification পাঠায়।

Progress thread-এর predicate:

```cpp
return update_progress || completed;
```

অর্থাৎ, নতুন progress update অথবা download completion—যেকোনো একটি ঘটলে thread জাগতে পারে।

Processor-এর predicate:

```cpp
return completed;
```

এটি download শেষ না হওয়া পর্যন্ত অপেক্ষা করে।

এই design-এ completion notification হারিয়ে গেলেও state হারিয়ে যায় না: `completed` true থাকলে পরবর্তী predicate check-এ wait এড়িয়ে যাওয়া সম্ভব।

**Implementation note:** এখানে progress update-গুলো coalesce হতে পারে। অর্থাৎ প্রতিটি block-এর জন্য আলাদা progress message নিশ্চিত নয়। কিন্তু final cumulative string Processor পড়তে পারে, এবং completion state-এর কারণে Progress thread-এর data wait-এ অনির্দিষ্টকাল আটকে থাকার সমস্যাটি সমাধান করা হয়েছে।

## 6. Important engineering observations

### A. `join()` does not synchronize shared data by itself

```cpp
fetcher.join();
prog.join();
processor.join();
```

`join()` সংশ্লিষ্ট thread-এর completion পর্যন্ত অপেক্ষা করে। কিন্তু চলমান thread-গুলোর মধ্যে shared data access নিরাপদ করার বিকল্প এটি নয়।

### B. A Boolean flag is not an event queue

```cpp
update_progress = true;
```

এই flag update হয়েছে—এটি জানায়, কিন্তু কতবার update হয়েছে তা গণনা করে না।

প্রতিটি block-এর progress event নিশ্চিতভাবে process করা প্রয়োজন হলে counter, queue বা উপযুক্ত event mechanism বিবেচনা করতে হবে।

### C. Avoid waiting on the wrong condition variable

Progress thread যদি `data_cv`-তে অপেক্ষা করে, তাহলে শুধু `completed_cv.notify_all()` পাঠিয়ে তাকে নিশ্চিতভাবে জাগানো যায় না।

Wait predicate এবং notification mechanism একই synchronization design-এর অংশ হতে হবে।

### D. Protect each shared state consistently

যে mutex দিয়ে `sdata`, `update_progress` এবং `completed` access করা হচ্ছে, সেই mutex-এর অধীনেই তাদের read/write পরিচালনা করা উচিত।

এতে data race এড়ানো যায় এবং predicate-এর state consistent থাকে।

### E. Distinguish waiting from busy-polling

`while(true)` একটি loop structure। কিন্তু `wait()` ব্যবহার করলে thread blocked থাকতে পারে। তাই loop-এর iteration count দেখে CPU usage সম্পর্কে সিদ্ধান্ত নেওয়া ঠিক নয়।

---

# Final Summary

| Concept | What I learned |
|---|---|
| Mutex | Shared state-এর conflicting access synchronize করে |
| `lock_guard` | Scope-based automatic locking/unlocking |
| `unique_lock` | Flexible lock ownership; condition-variable waiting-এর জন্য প্রয়োজন |
| Condition variable | Thread-কে wait করায় এবং state পুনরায় পরীক্ষা করার সুযোগ দেয় |
| Predicate | Thread-এর এগোনোর প্রকৃত condition নির্ধারণ করে |
| Lost wakeup | State মনে না রেখে শুধু notification-এর ওপর নির্ভর করার ঝুঁকি |
| Spurious wakeup | Notification ছাড়াও wait return করতে পারে |
| `notify_one()` | একজন waiting thread-কে জাগানোর চেষ্টা |
| `notify_all()` | সব waiting thread-কে জাগানোর চেষ্টা |
| `join()` | Thread completion-এর জন্য অপেক্ষা করে |
| Boolean flag | State জানায়, কিন্তু প্রতিটি event-এর count সংরক্ষণ করে না |

**My main takeaway:** Multithreading-এর ক্ষেত্রে শুধু thread তৈরি করলেই হয় না। Shared state, mutex ownership, waiting conditions, notification এবং thread termination—সবগুলো একসঙ্গে বিশ্লেষণ করতে হয়।

এই ধারণাগুলো বুঝতে পারলে concurrent C++ program-এ blocking, data race এবং synchronization-related bug বিশ্লেষণ করা অনেক সহজ হবে।
