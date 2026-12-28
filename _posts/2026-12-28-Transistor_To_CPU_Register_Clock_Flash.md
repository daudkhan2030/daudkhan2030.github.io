---
title: "Transistor থেকে CPU Register: Clock, Pipeline ও Flash Memory"
date: 2026-12-28
layout: single
categories:
  - systems
tags:
  - embedded
  - cpu
  - hardware
---

C++ code শেষ পর্যন্ত চলে transistor-এর ওপর। এই নোটে নিচ থেকে ওপরে ধাপগুলো সাজিয়েছি।

---

## 1. ধাপগুলো এক নজরে

```text
Transistor (MOSFET)
   ↓
Logic gate (NOT, AND, OR, NAND, XOR)
   ↓
Latch / Flip-flop      → 1 bit ধরে রাখে
   ↓
Register               → অনেকগুলো flip-flop একসাথে
   ↓
CPU (register file + ALU + control unit)
```

**MOSFET কেন?** Gate-এ voltage দিলে সেটা on/off হয়, আর gate দিয়ে প্রায় কোনো স্থির current যায় না। তাই আধুনিক CPU, RAM আর MCU মূলত MOSFET (CMOS) দিয়ে তৈরি। BJT এখনো analog আর power circuit-এ চলে।

---

## 2. Clock কী করে?

- Flip-flop **clock edge**-এ নতুন value নেয়।
- দুই edge-এর মাঝে power থাকলে value নিজেই ধরে রাখে।
- 16 MHz clock মানে প্রতি সেকেন্ডে 16 million cycle।

⚠️ Clock বেশি মানেই সবসময় দ্রুত নয়। এক cycle-এ কতটা কাজ হয়, সেটাও দেখতে হয়।

---

## 3. Instruction কীভাবে চলে: 5-stage pipeline

RISC CPU বোঝানোর classic model:

`Fetch → Decode → Execute → Memory → Write back`

| Clock | Instr 1 | Instr 2 | Instr 3 | Instr 4 | Instr 5 |
|---|---|---|---|---|---|
| 1 | Fetch | | | | |
| 2 | Decode | Fetch | | | |
| 3 | Execute | Decode | Fetch | | |
| 4 | Memory | Execute | Decode | Fetch | |
| 5 | Write back | Memory | Execute | Decode | Fetch |

👉 একটা instruction-এর পাঁচ ধাপ লাগে, কিন্তু pipeline ভরে গেলে আদর্শ অবস্থায় প্রতি clock-এ একটা করে শেষ হয়। বাস্তবে branch আর memory-র অপেক্ষায় এটা কমে।

---

## 4. ISA: software আর hardware-এর চুক্তি

**ISA (Instruction Set Architecture)** ঠিক করে CPU কোন instruction বোঝে।

- **AArch64 (64-bit ARM):** প্রতিটা instruction 4 byte।
- **x86-64:** instruction 1 থেকে 15 byte।
- **RISC-V:** open ISA, ব্যবহার করতে licence fee লাগে না।

"64-bit CPU" বলতে মূলত general-purpose register আর integer হিসাব 64-bit। বাকি অংশ আলাদা হতে পারে, যেমন SIMD register 128, 256 বা 512 bit।

---

## 5. Memory-র স্তর

| স্তর | কী দিয়ে তৈরি | গতি | Power গেলে data |
|---|---|---|---|
| Register | Flip-flop বা ছোট SRAM-জাতীয় cell | সবচেয়ে দ্রুত | মুছে যায় |
| Cache / SRAM | সাধারণত 6 transistor প্রতি bit | খুব দ্রুত | মুছে যায় |
| DRAM | 1 transistor + 1 capacitor, নিয়মিত refresh লাগে | মাঝারি | মুছে যায় |
| Flash | Charge আটকে রাখা transistor | সবচেয়ে ধীর | **থেকে যায়** |

---

## 6. Power ছাড়া Flash কীভাবে মনে রাখে?

```text
Control gate
────────────  insulator
Floating gate   ← electron এখানে আটকে থাকে
────────────  insulator
Silicon channel (source ↔ drain)
```

1. **Program:** বেশি voltage দিয়ে electron-কে insulator পার করে floating gate-এ ঢোকানো হয়।
2. **Read:** electron থাকলে transistor চালু হতে বেশি voltage লাগে। এই পার্থক্য দেখেই bit পড়া হয়।
3. **Erase:** উল্টো দিকে voltage দিয়ে electron বের করা হয়।

👉 সাধারণ নিয়মে **erased = 1**, **programmed = 0**। তাই খালি flash পড়লে `0xFF` দেখা যায়।

👉 Flash block ধরে erase হয়, আর প্রতিটা block নির্দিষ্ট সংখ্যক বার erase করা যায়। Firmware থেকে একই জায়গায় বারবার লেখা তাই এড়ানো উচিত।

অনেক SSD আর memory card-এ একটা cell-এ একাধিক bit থাকে, আর নতুন 3D NAND-এ floating gate-এর বদলে প্রায়ই charge-trap layer ব্যবহার হয়। মূল ধারণা একই।

---

## Embedded কাজে কেন লাগে?

- Setting বা calibration রাখতে হবে **flash/EEPROM**-এ, SRAM-এ নয়।
- Boot-এর সময় সেই data RAM-এ আনতে হয়।
- RAM কীভাবে ভাগ হয়: [Embedded RAM: .data, .bss, Heap ও Stack](/systems/2026/12/28/Embedded_RAM_Data_BSS_Heap_Stack.html)
