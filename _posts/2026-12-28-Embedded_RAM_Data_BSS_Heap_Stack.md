---
title: "Embedded RAM: .data, .bss, Heap ও Stack"
date: 2026-12-28
layout: single
categories:
  - systems
tags:
  - embedded
  - memory
  - rtos
---

MCU-তে RAM খুব কম। কোন variable কোথায় যায় জানলে memory overflow আর অদ্ভুত crash ধরা সহজ হয়।

C++ object-এর lifetime নিয়ে আলাদা নোট: [C++ Memory Layout](/notes/2026/06/03/CPP_Memory_Layout_Stack_Heap_Static_Global_Object_Lifetime.html)।

---

## 1. কোনটা কোথায় থাকে?

| Section | কী থাকে | কোথায় (সাধারণ MCU) |
|---|---|---|
| `.text` | Compiled code | Flash |
| `.rodata` | Constant data | Flash |
| `.data` | Initial value আছে (0 নয়) এমন global/static | RAM, শুরুর value flash-এ |
| `.bss` | Initial value নেই বা 0, এমন global/static | RAM |
| Heap | `new` / `malloc` | RAM |
| Stack | Local variable, return address, saved register | RAM |

⚠️ Global আর static variable **heap-এ থাকে না**। এগুলো `.data` বা `.bss`-এ থাকে।

এগুলো RAM chip-এর আলাদা অংশ নয়। Linker script আর startup code এই ভাগটা ঠিক করে।

---

## 2. নিজে দেখে নিন

```cpp
int motorSpeed = 10;         // .data
int errorCount;              // .bss
const int kMaxAxis = 6;      // .rodata
static int retryLimit = 3;   // .data
static int retryCount;       // .bss
```

`nm -C` চালিয়ে পেয়েছি (Linux, g++):

```text
B errorCount
D motorSpeed
b retryCount
d retryLimit
r kMaxAxis
```

`D/d` = `.data`, `B/b` = `.bss`, `r` = read-only। ছোট হাতের অক্ষর মানে symbol-টা ওই file-এর ভেতরেই সীমাবদ্ধ।

---

## 3. Power on হলে কী হয়?

1. Startup code `.data`-র শুরুর value flash থেকে RAM-এ copy করে।
2. `.bss` পুরোটা 0 করে।
3. Global object-এর constructor চালায়।
4. তারপর `main()` শুরু হয়।

👉 SRAM power ছাড়া কিছু মনে রাখে না। Machine আগের অবস্থা "মনে রাখলে" সেটা flash বা EEPROM-এ save করা ছিল।

---

## 4. Heap

- `new` দিয়ে শুরু, `delete` দিয়ে শেষ।
- সময় কতটা লাগবে তা অনিশ্চিত, আর fragmentation হতে পারে।
- তাই real-time বা safety-critical code-এ runtime-এ heap এড়ানো হয়, অথবা শুধু startup-এ allocate করা হয়।

বিকল্প হলো memory pool: [DRAM Memory Pooling](/engineering/2026/03/24/DRAM.html)।

---

## 5. Stack আর RTOS task

RTOS-এ **প্রতিটা task-এর নিজের stack** থাকে।

```cpp
#define CONTROL_TASK_STACK_BYTES 0x2000
```

- এই লাইন memory নেয় না, শুধু একটা সংখ্যার নাম দেয়।
- Memory নেওয়া হয় task তৈরির সময়, বা static array declare করলে।
- `0x2000` hexadecimal: 8192 byte = 8 KB, 2000 byte নয়।

⚠️ `xTaskCreate()`-এ stack size-এর একক দেখে নিন। মূল FreeRTOS-এ এটা **word**, ESP-IDF-এ **byte**।

### Stack overflow-এর লক্ষণ

- হঠাৎ crash বা reset
- অন্য variable-এর value নিজে নিজে বদলে যাওয়া
- এমন bug যা জায়গা বদলায়

কমানোর উপায়: বড় array local না রাখা, গভীর recursion এড়ানো, আর RTOS-এর stack check চালু রাখা।

---

## 6. Struct-এর ভেতরে ফাঁকা জায়গা (padding)

```cpp
struct Mixed {
    std::int16_t id;
    std::int32_t position;
    std::int16_t state;
    std::int32_t speed;
};

struct Sorted {
    std::int32_t position;
    std::int32_t speed;
    std::int16_t id;
    std::int16_t state;
};
```

দুটোতেই একই চারটা variable, মোট 12 byte data। কিন্তু:

```text
sizeof(Mixed)  = 16
sizeof(Sorted) = 12
```

Alignment-এর জন্য compiler `Mixed`-এ 4 byte ফাঁকা রাখে। এমন 1000টা object থাকলে 4000 byte বাঁচে শুধু ক্রম বদলে।

---

## মনে রাখার জন্য

- **.data / .bss:** পুরো program জুড়ে থাকে
- **Heap:** নিজে নিতে হয়, নিজে ছাড়তে হয়
- **Stack:** function শেষ হলে জায়গা ফেরত
