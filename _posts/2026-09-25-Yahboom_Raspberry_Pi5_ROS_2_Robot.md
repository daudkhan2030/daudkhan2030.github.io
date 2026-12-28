---
title: "Yahboom Raspberry Pi 5 ROS 2 Robot"
date: 2026-09-25
layout: single
categories: 
  - robotics
permalink: /engineering/2026/09/25/Yahboom_Raspberry_Pi5_ROS_2_Robot.html
tags:
  - ROS2
  - Raspberry Pi 5
---

# Yahboom Raspberry Pi 5 ROS 2 Robot

### Embedded System Bring-up, ROS 2 Control Path & micro-ROS Analysis

এই project-এ আমি একটি **Yahboom Raspberry Pi 5 ROS 2 Robot** ব্যবহার করে একটি বাস্তব robotic embedded system-এর software এবং communication path layer-by-layer investigate করেছি।

আমার লক্ষ্য শুধু robot-কে remote controller দিয়ে চালানো ছিল না। বরং আমি বুঝতে চেয়েছি—

**Controller থেকে শুরু করে Linux input, ROS 2 node, `cmd_vel`, micro-ROS Agent, UART এবং MCU পর্যন্ত data কীভাবে যায় এবং প্রতিটি layer-এর দায়িত্ব কী।**

> **Controller → Linux Input → ROS 2 → Application Node → `cmd_vel` → micro-ROS Agent → UART → MCU → Motors**

MCU firmware এবং motor-driver implementation Raspberry Pi-এর মধ্যে পাওয়া যায়নি। তাই সেই অংশগুলোকে আমি intentionally **Not yet confirmed / Under investigation** হিসেবে রেখেছি।

---

## 🎯 Project Objective

এই project-এর মাধ্যমে আমি মূলত নিচের বিষয়গুলো practically investigate করেছি:

* Real Linux-based embedded platform bring-up
* ROS 2 node এবং message flow বোঝা
* USB HID controller input tracing
* Linux `/dev/input/event*` device analysis
* `joy_node` এবং custom controller application analysis
* ROS 2 `Joy` → `Twist` conversion বোঝা
* `cmd_vel` control path trace করা
* USB-to-UART communication analysis
* CP2102 এবং Linux serial driver identification
* micro-ROS Agent investigation
* Serial-port ownership এবং duplicate process debugging
* Controller software-এর application-level bug identify এবং fix করা
* Confirmed information এবং assumption আলাদা করে document করা

---

# 🏗️ System Architecture

```text
┌──────────────────┐
│  Hand Controller  │
└────────┬─────────┘
         │
         ▼
┌──────────────────────┐
│ USB Receiver         │
│ DragonRise 0079:181c│
└────────┬─────────────┘
         │
         ▼
┌──────────────────────┐
│ Linux Input Device   │
│ /dev/input/event5    │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────┐
│ joy_node             │
└────────┬─────────────┘
         │ Joy
         ▼
┌──────────────────────┐
│ yahboom_joy.py       │
│ user_jetson()        │
└────────┬─────────────┘
         │ Twist
         ▼
┌──────────────────────┐
│ cmd_vel              │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────┐
│ micro-ROS Agent      │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────┐
│ /dev/ttyUSB0         │
│ CP2102 / UART        │
│ 921600 baud          │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────┐
│ MCU Firmware         │
│ (not yet identified) │
└────────┬─────────────┘
         │
         ▼
      Motors
```

---

# 🖥️ Hardware / Software Environment

| Component           | Configuration                        |
| ------------------- | ------------------------------------ |
| SBC                 | Raspberry Pi 5                       |
| OS                  | Debian 12 (Bookworm)                 |
| Kernel              | `6.6.31+rpt-rpi-2712`                |
| Architecture        | `aarch64`                            |
| ROS                 | ROS 2 Humble                         |
| Yahboom ROS Image   | `yahboomtechnology/ros-humble:4.1.2` |
| Controller Receiver | DragonRise `0079:181c`               |
| Linux Input         | `/dev/input/event5`                  |
| USB-UART            | Silicon Labs CP2102                  |
| USB ID              | `10c4:ea60`                          |
| Serial Device       | `/dev/ttyUSB0`                       |
| Driver              | `cp210x`                             |
| Baud Rate           | `921600`                             |
| micro-ROS Agent     | `microros/micro-ros-agent:humble`    |
| LiDAR               | Not connected                        |
| MCU Model           | Not yet confirmed                    |
| Motor Driver        | Not yet confirmed                    |

---

# 1️⃣ Network Bring-up

প্রথম challenge ছিল ROS 2 নয় — **Raspberry Pi-এর network access**।

প্রথমে:

```bash
ssh pi@192.168.0.203
```

এবং একই address-এ `ping` কাজ করছিল না।

Investigation করার পর দেখা যায় Raspberry Pi নিজেই `Micro_ros` নামে একটি Wi-Fi network provide করছে।

Surface Pro 7 থেকে:

```text
Surface Wi-Fi: 10.42.0.83/24
Pi:            10.42.0.1
Gateway:       10.42.0.1
```

Source-specific ping দিয়ে connection verify করা হয়:

```bash
ping -S 10.42.0.83 10.42.0.1
```

Result:

```text
Successful
~5–6 ms response
TTL 64
```

এরপর SSH-এর জন্য Ed25519 public-key authentication configure করি।

Verification:

```bash
ssh -o BatchMode=yes \
-i %USERPROFILE%\.ssh\id_ed25519 \
pi@10.42.0.1 "echo SSH_OK"
```

Result:

```text
SSH_OK
```

এর ফলে Surface Pro 7 থেকেই Raspberry Pi-এর complete diagnostic investigation করা সম্ভব হয়।

---

# 2️⃣ USB / Serial Interface Investigation

পরবর্তী ধাপে আমি investigate করি Raspberry Pi কীভাবে lower-level controller-এর সাথে communicate করছে।

Linux-এ পাওয়া যায়:

```text
/dev/ttyUSB0
```

`lsusb` এবং `udevadm` analysis থেকে identify করা হয়:

```text
Silicon Labs CP2102
Vendor/Product: 10c4:ea60
Driver: cp210x
```

এখানে একটি গুরুত্বপূর্ণ observation ছিল:

> `/dev/ttyUSB0` পাওয়া মানেই MCU identify হয়ে গেছে — এমন নয়।

তাই আমি আলাদা করে verify করি:

* USB device identity
* USB-to-UART bridge
* Linux driver
* Serial device
* Port permissions
* কোন process serial port ব্যবহার করছে
* micro-ROS session established কিনা

---

# 3️⃣ micro-ROS Agent Investigation

Serial port-এর ownership investigate করার সময় দেখা যায় একাধিক `micro_ros_agent` process একই serial interface ব্যবহার করার চেষ্টা করছিল।

একটি active session ছিল এবং অন্যটি duplicate container থেকে running ছিল।

Duplicate process বন্ধ করার পর active agent ছিল:

```text
micro_ros_agent serial --dev /dev/ttyUSB0 -b 921600 -v4
```

Active container:

```text
microros/micro-ros-agent:humble
```

Serial interface:

```text
/dev/ttyUSB0
```

Baud rate:

```text
921600
```

Agent log-এ:

```text
session established
```

দেখা যায়।

MCU client-এর communication session-এ:

```text
4 datawriters
4 datareaders
```

create হয়েছিল।

তবে এই readers/writers-এর exact ROS topic names তখনো নিশ্চিত করা যায়নি।

তাই আমি সেটাকে **Under Investigation** হিসেবে রেখেছি।

---

# 4️⃣ Controller Debugging

Linux controller detect করছিল এবং:

```text
joy_node
```

running ছিল।

তারপরও robot move করছিল না।

এখানে আমি hardware পরিবর্তন না করে application-level data path investigate করি।

`yahboom_joy.py`-এর `user_jetson()` function analysis করে তিনটি গুরুত্বপূর্ণ issue পাওয়া যায়।

---

## Issue 1 — `Joy_active`

Initially:

```python
Joy_active = False
```

ছিল।

ফলে `buttons[7]` activate না করা পর্যন্ত movement command generate হচ্ছিল না।

Debugging-এর জন্য এটিকে:

```python
Joy_active = True
```

করা হয়।

---

## Issue 2 — Button Index

Controller-এর available button range-এর বাইরে:

```python
buttons[11]
```

access করার চেষ্টা হচ্ছিল।

ফলে callback-এর movement command publishing-এর আগেই failure হওয়ার সম্ভাবনা ছিল।

এটি array boundary check-এর মাধ্যমে handle করা হয়।

---

## Issue 3 — Joystick Axis

Controller-এর idle state investigate করে দেখা যায়:

```text
axes[2] = -32767
```

অর্থাৎ stick neutral অবস্থাতেও `axes[2]` একটি non-zero value দিচ্ছিল।

Existing code এটিকে steering input হিসেবে ব্যবহার করছিল।

Steering input-এর জন্য:

```text
axes[3]
```

ব্যবহার করা হয়।

---

# 5️⃣ Controller থেকে Robot Movement

এই changes-এর পর controller দিয়ে robot সফলভাবে move করে:

```text
Forward
Backward
Left
Right
```

Movement-এর জন্য আলাদা করে manually motor command পাঠানো হয়নি।

Controller input থেকেই complete path কাজ করেছে:

```text
Controller
    ↓
/dev/input/event5
    ↓
joy_node
    ↓
Joy
    ↓
yahboom_joy
    ↓
Twist
    ↓
cmd_vel
    ↓
micro-ROS Agent
    ↓
/dev/ttyUSB0
    ↓
CP2102
    ↓
MCU communication
    ↓
Robot movement
```

Current application-level mapping:

```text
axes[1] → linear.x
axes[3] → angular.z

linear.y = 0
```

---

# 6️⃣ Important Debugging Lesson

এই project-এর সবচেয়ে গুরুত্বপূর্ণ learning ছিল:

> **"Robot does not move" মানেই motor বা MCU problem নয়।**

এই case-এ controller এবং Linux input device ঠিকমতো কাজ করছিল।

Problem ছিল application layer-এর controller handling-এর মধ্যে।

অর্থাৎ:

```text
Hardware
   ↓
Linux
   ↓
ROS 2
   ↓
Application
   ↓
Control command
```

প্রতিটি layer independently verify করা দরকার।

একসাথে hardware, ROS configuration এবং application code পরিবর্তন না করে আমি step-by-step নিচের order follow করেছি:

```text
Device
  ↓
Driver
  ↓
Process ownership
  ↓
Communication session
  ↓
Application logic
  ↓
Physical movement
```

---

# 7️⃣ Confirmed vs. Not Yet Confirmed

## ✅ Confirmed

* Raspberry Pi network connectivity
* SSH access
* USB controller detection
* Linux input device `/dev/input/event5`
* `joy_node`
* `yahboom_joy`
* Controller axis mapping
* `Joy` → `Twist` conversion path
* `cmd_vel` application path
* CP2102 USB-UART bridge
* `/dev/ttyUSB0`
* `cp210x` driver
* `921600` baud rate
* micro-ROS Agent
* micro-ROS session establishment
* Physical controller successfully driving the robot

## 🔍 Under Investigation

* Exact micro-ROS reader/writer topic mapping
* MCU model
* MCU firmware
* Motor-driver IC
* MCU-side command processing
* `cmd_vel` → MCU → motor/PWM path
* LiDAR pipeline
* `servo_s1` / `servo_s2` hardware behavior

---

# 8️⃣ My Embedded-System Debugging Method

এই project-এ আমি প্রতিটি layer-এর জন্য ছয়টি প্রশ্ন follow করেছি:

### 1. Who generates the data?

কোন component data তৈরি করছে?

### 2. Who receives it?

পরবর্তী component কে?

### 3. What is the data?

`Joy`, `Twist`, serial packet — কোন ধরনের data?

### 4. Which interface carries it?

USB, Linux device, ROS 2 topic, UART ইত্যাদি।

### 5. Which process owns it?

কোন process বা node actual communication handle করছে?

### 6. What physical behavior occurs?

শেষ পর্যন্ত hardware-এ কী change হচ্ছে?

এই approach-এর মাধ্যমে robot-কে একটি single black box হিসেবে না দেখে layer-by-layer analyze করা সম্ভব হয়েছে।

---

# 9️⃣ Relation to Embedded / ADAS

এই robot কোনো ADAS system নয়।

তবে embedded system analysis-এর perspective থেকে architecture-level কিছু common concept আছে।

একটি robotic system-এ:

```text
Input
  ↓
Processing
  ↓
Communication
  ↓
Control
  ↓
Actuation
```

ADAS system-এও একই ধরনের reasoning প্রয়োজন:

```text
Sensor
  ↓
Pre-processing
  ↓
Perception
  ↓
Decision / Control
  ↓
Vehicle Interface
```

Hardware এবং algorithms আলাদা হলেও debugging question একই ধরনের:

* কোন processor data তৈরি করছে?
* কোন interface ব্যবহার হচ্ছে?
* কোন component data consume করছে?
* কোথায় data transform হচ্ছে?
* কোন layer failure-এর জন্য responsible?

এই project-এর মাধ্যমে আমি এই ধরনের **system-level tracing এবং interface-level debugging** practically করার সুযোগ পেয়েছি।

---

# 🔧 Technologies / Tools

* Raspberry Pi 5
* Linux / Debian
* ROS 2 Humble
* micro-ROS
* Docker
* Python
* C/C++ embedded-system concepts
* USB HID
* Linux input subsystem
* USB-to-UART
* CP2102
* UART
* SSH
* System/process debugging
* ROS 2 nodes and messages

---

# 📌 Current Status

বর্তমানে:

```text
Surface Pro 7
      ↓
SSH
      ↓
Raspberry Pi 5
      ↓
ROS 2
      ↓
Controller
      ↓
Robot Movement
```

কাজ করছে।

পরবর্তী milestone হলো:

```text
cmd_vel
   ↓
micro-ROS
   ↓
UART
   ↓
MCU
   ↓
Motor control / PWM
```

এই complete path-টি MCU firmware এবং motor-driver level পর্যন্ত trace করা।

---

# 🚀 Next Steps

1. `/joy` এবং `/cmd_vel` runtime visibility investigate করা
2. micro-ROS Agent-এর 4 readers / 4 writers-এর actual topic mapping identify করা
3. MCU model identify করা
4. MCU firmware investigation করা
5. MCU-side motor-control path trace করা
6. `cmd_vel` থেকে motor command/PWM পর্যন্ত নাম ধরে mapping করা
7. LiDAR connect করে sensor-data pipeline investigate করা
8. নিজের ROS 2 node তৈরি করা

---

## Final Takeaway

এই project-এর লক্ষ্য ছিল শুধু একটি robot চালানো নয়।

আমার লক্ষ্য ছিল একটি real embedded platform-এর ভিতরের **data flow, interfaces, processes এবং control path** নিজে হাতে trace করা।

আমি এই project-টিকে তিনটি ধাপে দেখছি:

```text
1. Make it work
        ↓
2. Understand why it works
        ↓
3. Write my own software
```

**গাড়ি চালানো ছিল শুরু।
System-এর ভিতর দিয়ে command কীভাবে travel করে সেটা বোঝাই ছিল মূল লক্ষ্য।**

