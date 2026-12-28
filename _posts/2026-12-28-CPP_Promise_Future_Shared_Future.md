---
title: "C++ Promise, Future & shared_future: Thread থেকে Result ফেরত আনা"
date: 2026-12-28
layout: single
categories:
  - engineering
tags:
  - Multithread
  - Concurrency
  - cpp
---

একটা thread কাজ করছে, আর আরেকটা thread সেই কাজের **result** চায়। `std::promise` আর `std::future` ঠিক এই কাজের জন্য।

Mutex আর condition variable নিয়ে আগের নোট: [C++ Multithreading](/engineering/2026/10/23/Multithreading_Mutex_Thread_Synchronization.html)।

---

## 1. মূল ধারণা

- **Promise:** producer এখানে result রাখে।
- **Future:** consumer এখান থেকে result নেয়।
- **Shared state:** দুটোর মাঝের জায়গা, যেখানে result বা exception জমা থাকে।

```text
Producer thread                      Consumer thread
set_value(42)  →  [ shared state ]  →  get()
```

`get()` result ready না হওয়া পর্যন্ত অপেক্ষা করে। এই অপেক্ষার জন্য নিজে mutex লিখতে হয় না।

---

## 2. একজন consumer: `std::future`

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <thread>

int readSensorOffset()
{
    std::this_thread::sleep_for(std::chrono::milliseconds(200));
    return 42;
}

void calibrate(std::promise<int> result)
{
    result.set_value(readSensorOffset());
}

int main()
{
    std::promise<int> promise;
    std::future<int> offset = promise.get_future();

    std::thread worker(calibrate, std::move(promise));

    std::cout << "Waiting...\n";
    std::cout << "Offset = " << offset.get() << '\n';

    worker.join();
}
```

Output:

```text
Waiting...
Offset = 42
```

⚠️ `std::future`-এর `get()` **একবারই** ডাকা যায়। এরপর `offset.valid()` হয় `false`।

⚠️ দুই thread থেকে একই `std::future` object-এ একসাথে `get()` ডাকা নিরাপদ নয়।

---

## 3. একাধিক consumer: `std::shared_future`

একই result কয়েকটা thread-এর লাগলে `share()` দিয়ে `shared_future` বানাতে হয়।

```cpp
#include <future>
#include <iostream>
#include <sstream>
#include <thread>

void consumer(int id, std::shared_future<int> offset)
{
    std::ostringstream line;
    line << "Consumer " << id << " got " << offset.get() << '\n';
    std::cout << line.str();
}

int main()
{
    std::promise<int> promise;
    std::shared_future<int> offset = promise.get_future().share();

    std::thread first(consumer, 1, offset);
    std::thread second(consumer, 2, offset);

    promise.set_value(42);

    first.join();
    second.join();
}
```

দুটো consumer-ই `42` পায়, তবে কে আগে print করবে তা নিশ্চিত নয়।

👉 প্রত্যেক thread-কে `shared_future`-এর **নিজের copy** দিয়েছি (pass by value)। সবগুলো copy একই shared state দেখে।

---

## 4. Producer fail করলে: exception পাঠানো

```cpp
#include <exception>
#include <future>
#include <iostream>
#include <stdexcept>
#include <thread>

void calibrate(std::promise<int> result, bool sensorConnected)
{
    try {
        if (!sensorConnected) {
            throw std::runtime_error("sensor not connected");
        }
        result.set_value(42);
    } catch (...) {
        result.set_exception(std::current_exception());
    }
}

int main()
{
    std::promise<int> promise;
    std::future<int> offset = promise.get_future();
    std::thread worker(calibrate, std::move(promise), false);

    try {
        int value = offset.get();
        std::cout << "Offset = " << value << '\n';
    } catch (const std::exception& e) {
        std::cout << "Calibration failed: " << e.what() << '\n';
    }

    worker.join();
}
```

Output:

```text
Calibration failed: sensor not connected
```

কী ঘটে:

1. Producer exception ধরে `set_exception()` দিয়ে shared state-এ রাখে।
2. Consumer `get()` ডাকলে exception আবার throw হয়।
3. Consumer নিজের `catch` block-এ সেটা সামলায়।

`throw` না করেও exception রাখা যায়:

```cpp
result.set_exception(
    std::make_exception_ptr(std::runtime_error("sensor not connected")));
```

⚠️ Producer value বা exception কিছুই না রেখে promise নষ্ট করলে consumer পায় `std::future_error` (broken promise)। অর্থাৎ consumer চিরকাল আটকে থাকে না।

---

## 5. কখন কোনটা?

| দরকার | ব্যবহার |
|---|---|
| Shared data রক্ষা করা | `std::mutex` |
| কোনো condition-এর জন্য বারবার অপেক্ষা (যেমন queue) | `std::condition_variable` |
| একটা result, একজন consumer | `std::promise` + `std::future` |
| একটা result, অনেক consumer | `std::promise` + `std::shared_future` |

**মনে রাখার জন্য:** promise একবারের চিঠি। বারবার data পাঠাতে হলে queue লাগবে।

Embedded project-এ exception বন্ধ থাকলে (`-fno-exceptions`) 4 নম্বর পদ্ধতি চলবে না। তখন result-এর সাথে error code পাঠাতে হয়।
