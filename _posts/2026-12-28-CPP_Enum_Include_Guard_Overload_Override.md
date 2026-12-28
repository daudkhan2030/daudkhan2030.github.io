---
title: "C++ Notes: enum vs #define, Include Guard, Overload vs Override"
date: 2026-12-28
layout: single
categories:
  - engineering
tags:
  - cpp
---

বড় C++ codebase পড়তে গেলে এই তিনটা জিনিস বারবার সামনে আসে।

---

## 1. `#define` না `enum`?

```cpp
#define LEVEL_LOW    5
#define LEVEL_MEDIUM 6
#define LEVEL_HIGH   7
```

```cpp
enum Level {
    LOW = 5,
    MEDIUM,
    HIGH
};
```

দুটোতেই value 5, 6, 7। পার্থক্য:

| | `#define` | `enum` |
|---|---|---|
| কে সামলায় | Preprocessor, শুধু text বদলায় | Compiler |
| নিজের type | নেই | আছে |
| Scope | মানে না | মানে |
| Debugger-এ নাম | সাধারণত দেখা যায় না | দেখা যায় |

### আধুনিক C++: `enum class`

```cpp
enum class MotorState {
    Idle,
    Running,
    Error
};

MotorState state = MotorState::Running;
```

- নাম লিখতে হয় `MotorState::Running`, তাই অন্য enum-এর সাথে নাম মেলে না।
- নিজে থেকে `int` হয়ে যায় না, তাই ভুল তুলনা compiler ধরে ফেলে।

👉 নতুন code-এ `enum class`, আর একক constant-এর জন্য `constexpr` ভালো।

### `typedef enum` কেন দেখা যায়?

C-তে `enum Level level;` লিখতে হয়। `typedef` দিলে শুধু `Level level;` লেখা যায়। C++-এ এটা লাগে না, তবে C থেকে আসা header-এ দেখা যায়।

---

## 2. Include guard

`#include` মানে header-এর লেখা **হুবহু copy-paste**। একই header দুবার ঢুকলে একই class দুবার define হয়, আর compile error আসে।

```cpp
#ifndef MOTOR_H
#define MOTOR_H

class Motor {
public:
    void start();
};

#endif
```

1. প্রথমবার `MOTOR_H` নেই, তাই ভেতরের অংশ ঢোকে।
2. দ্বিতীয়বার `MOTOR_H` আছে, তাই পুরোটা বাদ যায়।

`#pragma once` একই কাজ করে। এটা standard-এ নেই, তবে প্রচলিত সব compiler মানে।

⚠️ Guard কাজ করে **একটা `.cpp` file-এর ভেতরে**। Header-এ সাধারণ function-এর body লিখে দুটো `.cpp`-তে include করলে linker error আসবে (multiple definition)। তখন `inline` লাগবে, বা body `.cpp`-তে সরাতে হবে।

---

## 3. Overload না override?

**Overload:** একই নাম, আলাদা parameter।

```cpp
class Logger {
public:
    void write(int code) { std::cout << "code " << code << '\n'; }
    void write(const std::string& text) { std::cout << "text " << text << '\n'; }
};
```

**Override:** base class-এর virtual function derived class-এ নতুন করে লেখা।

```cpp
class Module {
public:
    virtual ~Module() = default;
    virtual void start() { std::cout << "Module start\n"; }
};

class CameraModule : public Module {
public:
    void start() override { std::cout << "Camera start\n"; }
};
```

```cpp
CameraModule camera;
Module& module = camera;
module.start();   // Camera start
```

| | Overload | Override |
|---|---|---|
| কোথায় | সাধারণত একই class বা scope | Base → Derived |
| Parameter | আলাদা হতে হবে | একই হতে হবে |
| `virtual` | লাগে না | Base-এ লাগে |
| কখন ঠিক হয় | Compile time | Runtime |

👉 Derived class-এ সবসময় `override` লিখুন। Parameter ভুল হলে compiler সাথে সাথে জানাবে, না লিখলে চুপচাপ নতুন একটা function তৈরি হয়ে যেতে পারে।

আরও পড়ুন: [Virtual, Pure Virtual, Override](/engineering/2026/03/04/pure-virtual-override-abstraction.html)
