---
title: "বাইরে থেকে সার্ভার: Tailscale-এর গল্প — Part 2"
date: 2027-01-03
layout: single
categories:
  - notes
tags:
  - proxmox
  - tailscale
  - homelab
---

সার্ভার বাড়িতে চলছে। কিন্তু বাইরে গেলে ড্যাশবোর্ড খুলবে কীভাবে?

রাউটারে পোর্ট `8006` খুলে দিলে পুরো ইন্টারনেট দরজায় এসে দাঁড়ায়। সেই পথে যাইনি।

Tailscale দিয়ে শুধু নিজের ডিভাইস ঢোকে।

```text
ফোন → Tailscale → pve → Proxmox :8006
```

<img src="/images/proxmox/tailscale-phone-to-server.jpg" alt="ফোন থেকে হোম সার্ভারে প্রাইভেট টানেল" />

---

## সার্ভারে Tailscale

`root` শেলে:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

লগইন শেষে ড্যাশবোর্ডে মেশিন দেখা গেল। ভালো লাগল।

তারপর `sudo` লিখে ধাক্কা: `sudo: command not found`।

Proxmox-এ আমি তো আগে থেকেই `root`। এখানে `sudo` লাগে না।

---

## Serve চালু, পেজ খোলে না

```bash
tailscale serve --bg https+insecure://localhost:8006
```

কমান্ড বলল Success। ব্রাউজারে কিছুই এলো না। তিন-চার মিনিট অপেক্ষা। ফাঁকা।

কারণ লুকিয়ে ছিল প্রথম লাইনে:

```text
Serve is not enabled on your tailnet.
```

Tailscale-এর লিংক খুলে চালু করলাম:

- MagicDNS
- HTTPS Certificates
- Serve

তারপর আবার `serve`। এবার স্ট্যাটাস পরিষ্কার।

---

## Mac-এ খুলছে না, ফোনে খুলল

আরেকটা মজার ভুল। Tailscale ছিল ফোনে। Mac-এ ছিল না।

Tailscale ঠিকানা শুধু সেই ডিভাইসে খোলে, যেখানে Tailscale চালু। Mac থেকে খুলতে গিয়ে কিছুই আসেনি। ফোনে Safari খুলতেই ড্যাশবোর্ড।

```text
https://pve.<tailnet>.ts.net/
```

অথবা:

```text
https://100.x.x.x:8006
```

শুধু IP লিখলে Proxmox খোলে না। `https://` আর `:8006` দুটোই লাগে।

নিজের Tailscale IP:

```bash
tailscale ip -4
```

---

## দুই ঠিকানা, একই ঘর

| ঠিকানা | মানে |
| --- | --- |
| `100.x.x.x` | Tailscale-এর IP |
| `pve.<tailnet>.ts.net` | Tailscale-এর DNS নাম |

IP সরাসরি Proxmox-এর `8006`-এ যায়। নামওয়ালা ঠিকানা আগে Serve-এ যায়, তারপর একই পেজে পৌঁছায়। লগইন দুটোতেই এক।

<img src="/images/proxmox/home-vs-outside-access.jpg" alt="বাড়িতে বাড়ির IP, বাইরে Tailscale নাম" />

| কোথায় | কোন ঠিকানা |
| --- | --- |
| বাড়িতে Mac | `https://<SERVER-IP>:8006` |
| বাড়িতে ফোন, একই Wi-Fi | `https://<SERVER-IP>:8006` |
| বাইরে ফোন | Tailscale চালু, তারপর নামওয়ালা ঠিকানা |

মনিটরে `pve login:` দেখালে ঘাবড়ানোর কিছু নেই। সার্ভার চালু আছে। ড্যাশবোর্ড ব্রাউজারে।

Mac-এ আলাদা অ্যাপ লাগে না। ফোনে Safari-ই চলে। চাইলে **Proxmox VE Companion** অ্যাপ।

---

## শেষ কথা

ছোট্ট পিসিটা এখন বাড়ির সার্ভার। বাইরে থেকে ফোনেই ড্যাশবোর্ড খোলা যায়। রাউটারের দরজা বন্ধই রেখেছি।

আগের পর্ব: [Part 1](/notes/2027/01/03/Proxmox_Home_Server_Part1.html)
