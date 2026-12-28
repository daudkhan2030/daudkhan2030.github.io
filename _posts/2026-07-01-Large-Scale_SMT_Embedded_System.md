---
title: "👀Understanding a Large-Scale SMT Embedded System: RTOS Tasks, State Machines, Events, and Coordinators👛👛"
date: 2026-07-01
layout: single
categories:
  - systems
permalink: /engineering/2026/07/01/Large-Scale_SMT_Embedded_System.html
---
# Understanding a Large-Scale SMT Embedded System: RTOS Tasks, State Machines, Events, and Coordinators

## Overview

এই নোটটি একটি production-grade SMT (Surface Mount Technology) machine software architecture বিশ্লেষণের উপর ভিত্তি করে লেখা।

প্রথমদিকে আমার ধারণা ছিল:

```text
Many Tasks = Many CPU Cores
```

কিন্তু codebase analysis করার পরে বুঝলাম বাস্তবতা সম্পূর্ণ ভিন্ন।

এই system-এর complexity মূলত:

* CPU core count থেকে আসে না
* File count থেকেও পুরোপুরি আসে না

বরং আসে:

```text
Events
Triggers
State Machines
Coordinators
RTOS Tasks
Inter-Module Communication
```

এর interaction থেকে।

---

# System Architecture Summary

## Platform

```text
MCU Family:
32-bit MCU

RTOS:
ITRON-based RTOS

Execution Model:
Preemptive RTOS
```

```text
1 MCU Board
=
1 CPU Core
=
Many Concurrent RTOS Tasks
```

---

# Single Core ≠ Single Task

প্রথমদিকে অনেক engineer-এর মতো আমিও ভেবেছিলাম:

```text
1 Core
=
1 Task
```

বাস্তবে:

```text
1 Core
=
Many Tasks
+
RTOS Scheduler
```

উদাহরণ:

```text
Alarm Task
Motion Task
Conveyor Task
Network Task
Coordinator Task
HMI Task
```

সবগুলো একই CPU Core ব্যবহার করে।

---

# Concurrency vs Parallelism

## Concurrency

এই system-এর primary execution model:

```text
Task A
↓
Context Switch
↓
Task B
↓
Context Switch
↓
Task C
```

CPU খুব দ্রুত task পরিবর্তন করে।

ফলে মনে হয় সবকিছু একসাথে চলছে।

এটিই Concurrency.

---

## Parallelism

Parallelism মানে:

```text
Core 1 → Task A
Core 2 → Task B
Core 3 → Task C
```

অর্থাৎ সত্যিকারের simultaneous execution।
---

# Dual Robot Configuration

একটি গুরুত্বপূর্ণ discovery:

```text
CPU1
CPU2
```

দেখে প্রথমে multi-core মনে হতে পারে।

কিন্তু বাস্তবে:

```text
CPU1 = Separate Processor Board
CPU2 = Separate Processor Board
```

অর্থাৎ:

```text
Dual Robot
=
Two Independent MCU Boards
```

এক chip-এর দুই core নয়।

---

# Practical Mental Model

Single Robot:

```text
1 MCU Board
↓
1 Core
↓
100+ RTOS Tasks
```

Dual Robot:

```text
CPU1 Board
↓
100+ Tasks

CPU2 Board
↓
100+ Tasks
```

Communication হয়:

```text
Events
DIO
Inter-CPU Communication
```

এর মাধ্যমে।

---

# RTOS Task Count

Codebase scan অনুযায়ী:

```text
CreateTask()
```

call count:

| Scope                           | Count |
| ------------------------------- | ----: |
| Core application modules        | শতাধিক |
| All modules, including HMI      | আরও কিছু বেশি |
| RTOS Maximum Limit              | config-এ নির্দিষ্ট করা |

RTOS Configuration:

```cpp
#define MAX_TASKS (N)   // N: project অনুযায়ী ঠিক করা হয়
```

---

# Important Realization

অনেক engineer শুরুতে ভুল করে ধরে নেয়:

```text
State Class
=
RTOS Task
```

কিন্তু এই system-এ:

```text
State classes
Coordinator classes
```

সাধারণত RTOS Task নয়।

বরং:

```text
Existing RTOS Task
↓
Receives Event
↓
Calls State Handler
↓
State Machine Executes
```

---

# Emergency Stop Example

Flow:

```text
Sensor Detects Error
↓
Emergency Monitoring Task
↓
SendEvent(ALARM_STOP)
↓
State Machine Task Receives Event
↓
Trigger Assigned
↓
Alarm Stop State Handler
↓
Machine Stops
```

---

# State Machine Scale

Codebase analysis:

| Item                         |  Count |
| ---------------------------- | -----: |
| Trigger IDs                  | শতাধিক |
| Event IDs                    | কয়েক হাজার |
| State Classes                | শতাধিক |
| State Implementations        | কয়েক শ |
| Manufacturing Trigger States | প্রায় এক শ |

---

# Coordinator Scale

| Item                        | Count |
| --------------------------- | ----: |
| Coordinator Classes         | কয়েক শ |
| Coordinator Base Classes    | কয়েক ডজন |
| Coordinator Implementations | হাজারের কাছাকাছি |

---

# Unit Layer Scale

| Item           | Count |
| -------------- | ----: |
| Unit Headers   | কয়েক শ |
| Unit CPP Files | কয়েক শ |

---

# Event System Scale

Event count:

```text
Thousands of event definitions
```

Maximum supported:

```cpp
MAX_EVENT_ID = N;   // বর্তমান event সংখ্যার চেয়ে অনেক বেশি রাখা হয়
```

এই system-এর communication backbone মূলত Event Architecture।

---

# Trace Layer

Debugging-এর সময় তিনটি layer track করা সবচেয়ে গুরুত্বপূর্ণ:

```text
Trace Object
Trigger
Event
```

উদাহরণ:

```text
Trace Object ID
↓
Trigger ID
↓
Event ID
```

এই তিনটি layer অনুসরণ করলে বেশিরভাগ runtime behavior trace করা যায়।

---

# Conceptual State Hierarchy

```text
State Machine
│
├── Automatic Operation
├── Working
├── Waiting
│
├── Error Monitoring
│     │
│     └── Error Stop
│            │
│            ├── Alarm Stop
│            ├── Motion Stop
│            ├── Emergency Stop
│            └── ...
│
└── Error Recovery
```

---

# What Makes This System Large?

Initially I assumed:

```text
More CPU
=
More Complexity
```

After analysis:

```text
Complexity
≠ Core Count
```

Real complexity comes from:

```text
100+ RTOS Tasks
+
100+ Triggers
+
Thousands of Events
+
100+ State Classes
+
Hundreds of Coordinators
+
Inter-CPU Communication
```

and the relationships between them.

---

# Most Useful Mental Model

Instead of thinking:

```text
CPU
Register
Clock Cycle
Instruction
```

I found it more useful to think:

```text
Physical Event
↓
Sensor Input
↓
RTOS Task Wakeup
↓
Event Generation
↓
Trigger Selection
↓
State Transition
↓
Coordinator Action
↓
Machine Behavior Change
```

---

# Key Engineering Takeaway

For large SMT embedded systems:

```text
CPU executes instructions
RTOS schedules tasks
Events drive communication
Triggers select behavior
State Machines control flow
Coordinators synchronize modules
```

The machine is not primarily a collection of variables or files.

It is a network of:

```text
Tasks
Events
States
Coordinators
```

working together to transform real-world machine behavior into deterministic software behavior.

