---
title: "ছোট্ট পিসি, বড় সার্ভার: Proxmox বসানোর গল্প — Part 1"
date: 2027-01-03
layout: single
categories:
  - notes
tags:
  - proxmox
  - homelab
  - linux
---

ছোট্ট একটা Dell OptiPlex 7060 Micro কিনে ভেবেছিলাম, পেনড্রাইভ ঢোকাব, Proxmox বসবে, ব্যস।

হলো না।

প্রথমেই ইনস্টলার মুখ গম্ভীর করে বলল: **no harddisks found**।

ডিস্ক তো ভিতরেই আছে। তাহলে দেখছে না কেন?

```text
হার্ডওয়্যার → BIOS → USB → Proxmox → ব্রাউজার → পোস্ট-ইনস্টল
```

<img src="/images/proxmox/proxmox-mini-pc-desk.jpg" alt="হোম সার্ভারের মিনি পিসি" />

---

## ডিস্ক আছে, তবু নেই

রহস্যটা BIOS-এ। Dell ডিফল্টে স্টোরেজ রাখে **RAID On**। Proxmox-এর Linux সেই মোডে NVMe SSD চিনতে পারে না।

F2 চেপে ঢুকলাম।

**System Configuration → SATA Operation**

**RAID On** থেকে **AHCI**।

এরপর ইনস্টলার ডিস্ক দেখল। যেন আলো জ্বলে উঠল।

<img src="/images/proxmox/bios-ahci-vs-raid.jpg" alt="RAID On-এ ডিস্ক মেলে না, AHCI-তে NVMe দেখা যায়" />

> **no harddisks found** দেখলে আগে AHCI দেখুন।

---

## পেনড্রাইভই দরজা

ইনস্টলার উইন্ডোজে আলাদা করে চালাতে হয় না।

1. পেনড্রাইভ লাগান
2. চালুর সময় **F12**
3. USB বেছে নিন
4. **Install Proxmox VE (Graphical)**

ভেতরে যা সেট করেছি: দেশ, টাইমজোন, `root` পাসওয়ার্ড, হোস্টনেম `pve`, আর বাড়ির নেটওয়ার্কের IP।

ইনস্টল শেষ। রিবুট। পেনড্রাইভ খুলে নিলাম।

<img src="/images/proxmox/proxmox-install-to-browser.jpg" alt="USB থেকে ইনস্টল, তারপর ব্রাউজারে ড্যাশবোর্ড" />

---

## `grub>` দেখে একটু ভয়

রিবুটের পর পর্দায় হঠাৎ `grub>`। মনে হলো, সব শেষ।

আসলে বুট অন্য জায়গায় চলে গিয়েছিল। পেনড্রাইভ খোলা, **F12**, ভিতরের UEFI ডিস্ক। তারপর সার্ভার ঠিকমতো উঠল।

Proxmox-এর নিজের পর্দায় ডেস্কটপ নেই। শুধু লেখা থাকে:

```text
https://<SERVER-IP>:8006/
```

GUI অন্য কম্পিউটারের ব্রাউজারে।

---

## প্রথম লগইন

```text
https://<SERVER-IP>:8006
```

সার্টিফিকেটের সতর্কতা আসবে। এগিয়ে যান।

| ঘর | মান |
| --- | --- |
| User name | `root` |
| Realm | Linux PAM standard authentication |
| Password | ইনস্টলের সময় দেওয়া পাসওয়ার্ড |

এখান থেকেই VM, ডিস্ক, নেটওয়ার্ক। শেল লাগে কমান্ডের সময়।

দুই দরজা, একই সার্ভার:

- ব্রাউজারে **pve → Shell**
- Mac Terminal: `ssh root@<SERVER-IP>`

প্রথম SSH-এ জিজ্ঞেস করবে, এই মেশিন চেনেন কিনা। ঠিকানা নিজের সার্ভারের হলে `yes`।

---

## পোস্ট-ইনস্টল: লাল দাগ দেখে ভয় পাবেন না

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```

সাবস্ক্রিপশন নেই। তাই আমি যা বেছেছি:

| প্রশ্ন | পছন্দ |
| --- | --- |
| `pve-enterprise` | disable |
| `pve-no-subscription` | add / keep |
| Ceph | no |
| `pvetest` | no |
| সাবস্ক্রিপশন নোটিশ | no |
| High availability | disable |
| Corosync | disable |
| Update | yes |
| Reboot | yes |

স্ক্রিনে লাল `✗` দেখে মনে হয়েছিল কিছু ভেঙেছে। আসলে `no` বেছে নিলে স্ক্রিপ্ট এভাবেই লেখে।

আপডেটের সময় পর্দা চুপ করে থাকে। `Ctrl+C` নয়। শেষে রিবুট। ১–২ মিনিট পর আবার ড্যাশবোর্ড।

---

## এই পর্বের শিক্ষা

- ডিস্ক না দেখালে BIOS-এ AHCI
- ড্যাশবোর্ড ব্রাউজারে, পোর্ট `8006`
- লগইন `root`, realm Linux PAM
- একটি নোডে HA আর Corosync বন্ধ রাখা যায়

[Part 2](/notes/2027/01/03/Proxmox_Home_Server_Part2.html)-এ গল্পটা বাড়ির বাইরে চলে যায়।
