---
title: "CV"
layout: splash
permalink: /cv/
author_profile: false
classes: wide
---

<style>

/* ===== PAGE ===== */

.page{
  max-width:100% !important;
}

.page__content{
  max-width:100% !important;
}

body{
  background:
    radial-gradient(circle at top left, rgba(56,189,248,0.16), transparent 28%),
    radial-gradient(circle at bottom right, rgba(168,85,247,0.14), transparent 28%),
    #081120;
  color:white;
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
}

/* ===== MAIN LAYOUT ===== */

.glass-container{
  display:grid;
  grid-template-columns:320px minmax(0,1fr);
  gap:28px;
  margin-top:20px;
  align-items:start;
  width:100%;
}

/* ===== GLASS EFFECT ===== */

.glass{
  background:rgba(255,255,255,0.08);
  backdrop-filter:blur(18px);
  -webkit-backdrop-filter:blur(18px);
  border:1px solid rgba(255,255,255,0.12);
  box-shadow:0 8px 32px rgba(0,0,0,0.25);
}

/* ===== SIDEBAR ===== */

.sidebar{
  border-radius:28px;
  padding:28px;
  position:relative;
  width:100%;
  min-width:280px;
  box-sizing:border-box;
  overflow:visible;
  height:auto;
}

.name{
  font-size:2.3rem;
  font-weight:800;
  line-height:1.1;
  color:white;
}

.role{
  margin-top:10px;
  color:#7dd3fc;
  font-size:1rem;
  font-weight:600;
  line-height:1.6;
}

.summary{
  margin-top:20px;
  color:#dbeafe;
  line-height:1.9;
  font-size:0.95rem;
}

.section{
  margin-top:28px;
}

.section-title{
  color:#7dd3fc;
  text-transform:uppercase;
  letter-spacing:1px;
  font-size:0.8rem;
  font-weight:700;
  margin-bottom:14px;
}

.skill{
  display:inline-block;
  padding:8px 13px;
  margin:5px;
  border-radius:999px;
  background:rgba(255,255,255,0.08);
  border:1px solid rgba(255,255,255,0.12);
  color:#e0f2fe;
  font-size:0.82rem;
}

.lang{
  margin-bottom:10px;
  color:#dbeafe;
  line-height:1.6;
}

/* ===== MAIN ===== */

.main{
  display:flex;
  flex-direction:column;
  gap:24px;
}

.card{
  border-radius:28px;
  padding:32px;
  color:white;
}

.card-title{
  font-size:1.9rem;
  font-weight:800;
  margin-bottom:20px;
  color:white;
}

.hero-text{
  color:#dbeafe;
  line-height:1.95;
  font-size:1.03rem;
}

.highlight{
  color:#7dd3fc;
  font-weight:700;
}

/* ===== TIMELINE ===== */

.timeline{
  position:relative;
}

.timeline:before{
  content:"";
  position:absolute;
  left:118px;
  top:0;
  bottom:0;
  width:2px;
  background:rgba(255,255,255,0.12);
}

.timeline-item{
  display:grid;
  grid-template-columns:90px 1fr;
  gap:40px;
  margin-bottom:34px;
  position:relative;
}

.timeline-date{
  color:#7dd3fc;
  font-weight:700;
  font-size:0.95rem;
  line-height:1.8;
  white-space:nowrap;
}

.timeline-content{
  position:relative;
  padding-left:14px;
}

.timeline-content:before{
  content:"";
  width:13px;
  height:13px;
  border-radius:50%;
  background:#38bdf8;
  position:absolute;
  left:-25px;
  top:7px;
  box-shadow:0 0 16px rgba(56,189,248,0.85);
}

.timeline-content strong{
  display:block;
  color:white;
  margin-bottom:8px;
  font-size:1.05rem;
}

.timeline-content p{
  margin:0;
  color:#dbeafe;
  line-height:1.8;
}

/* ===== LOWER GRID ===== */

.grid-2{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:24px;
}

.small-card{
  border-radius:24px;
  padding:24px;
  color:white;
}

.small-title{
  font-size:1.15rem;
  font-weight:700;
  margin-bottom:16px;
  color:white;
}

.small-text{
  color:#dbeafe;
  line-height:1.9;
}

/* ===== MOBILE ===== */

@media(max-width:1200px){

  .glass-container{
    grid-template-columns:1fr;
  }

  .sidebar{
    position:relative;
    top:0;
    width:100%;
  }

}

@media(max-width:768px){

  .timeline:before{
    display:none;
  }

  .timeline-item{
    grid-template-columns:1fr;
    gap:8px;
  }

  .timeline-content:before{
    display:none;
  }

  .grid-2{
    grid-template-columns:1fr;
  }

  .card{
    padding:24px;
  }

  .name{
    font-size:2rem;
  }

  .card-title{
    font-size:1.6rem;
  }

}

</style>

<div class="glass-container">

<!-- ===== SIDEBAR ===== -->

<div class="sidebar glass">

<div class="name">
Khan Md<br>
Daud Ali
</div>

<div class="role">
Software Development Engineer<br>
(C++ / Robotics System Integration)
</div>

<div class="summary">

Software Development Engineer based in Nagoya, Japan, with 4+ years of production C++ development and system integration experience on large-scale industrial manufacturing equipment.

</div>

<div class="section">

<div class="section-title">
Core Skills
</div>

<span class="skill">C++</span>
<span class="skill">C</span>
<span class="skill">System Integration</span>
<span class="skill">Middleware Integration</span>
<span class="skill">ROS 2</span>
<span class="skill">micro-ROS</span>
<span class="skill">Ubuntu Linux</span>
<span class="skill">SILS</span>
<span class="skill">Unit Testing</span>
<span class="skill">Runtime Debugging</span>
<span class="skill">Log / Trace Analysis</span>
<span class="skill">Root-Cause Analysis</span>
<span class="skill">Detailed Design</span>
<span class="skill">Technical Documentation</span>
<span class="skill">Git / GitHub</span>
<span class="skill">Object Detection</span>
<span class="skill">Computer Vision</span>
<span class="skill">Deep Learning</span>
<span class="skill">Visual Studio</span>
<span class="skill">TortoiseSVN</span>
<span class="skill">Redmine</span>

</div>

<div class="section">

<div class="section-title">
Languages
</div>

<div class="lang">Bangla — Native</div>
<div class="lang">English — Business</div>
<div class="lang">Japanese — JLPT N3</div>
<div class="lang">Hindi / Urdu — Conversational</div>

</div>

</div>

<!-- ===== MAIN ===== -->

<div class="main">

<div class="card glass">

<div class="card-title">
Professional Summary
</div>

<div class="hero-text">

Software Development Engineer with <span class="highlight">4+ years of production C++ development experience</span> on large-scale industrial manufacturing equipment, working where application software meets middleware and hardware. My work covers requirements clarification, detailed design, implementation, simulation-based (SILS) verification, log and trace analysis, and root-cause analysis, together with software, middleware, and hardware teams in Japan.

Outside work, I build hands-on experience with <span class="highlight">Ubuntu Linux, ROS 2, and micro-ROS</span> through personal robotics projects, and I study the Autoware open-source ecosystem. My master’s research was on deep learning-based object detection for real-time edge systems.

I want to bring this C++ and system integration experience to <span class="highlight">autonomous driving and robotics software engineering.</span>

</div>

</div>

<div class="card glass">

<div class="card-title">
Professional Experience
</div>

<div class="timeline">

<div class="timeline-item">

<div class="timeline-date">
Jul 2022 –<br>
Present
</div>

<div class="timeline-content">
<strong>Software Engineer — SYSystem Co., Ltd. / 3SE Embedded Systems</strong>
<p>Nagoya, Aichi, Japan</p>
<p>C++ application software development for industrial SMT manufacturing equipment.</p>
</div>

</div>

<div class="timeline-item">

<div class="timeline-date">
Jul 2024 –<br>
Present
</div>

<div class="timeline-content">
<strong>SMT Equipment Application — Software Engineer</strong>
<p>Team of 4 | C++, TortoiseSVN, Redmine, SILS</p>
<p>Detailed design, C++ implementation, unit-test planning, and SILS verification of machine control functions on an established production codebase. System integration with middleware and hardware-related interfaces. Defect investigation through runtime debugging, trace analysis, and root-cause analysis. Architecture and detailed design documentation.</p>
</div>

</div>

<div class="timeline-item">

<div class="timeline-date">
Sep 2022 –<br>
Jun 2024
</div>

<div class="timeline-content">
<strong>SMT Equipment Application — Software Developer</strong>
<p>Team of 5 | C++, TortoiseSVN, Redmine, SILS</p>
<p>C++ development and improvement of large-scale existing application software: requirements analysis, production module changes, deliverable reviews, technical explanation materials, and standardization of inspection item sheets.</p>
</div>

</div>

<div class="timeline-item">

<div class="timeline-date">
Jan 2021 –<br>
May 2022
</div>

<div class="timeline-content">
<strong>Management Information System Executive — Rigs Marketing</strong>
<p>Dhaka, Bangladesh</p>
<p>Clarified operational requirements with internal stakeholders and translated them into software-supported sales workflows, including SFA, quotation, and pricing processes.</p>
</div>

</div>

<div class="timeline-item">

<div class="timeline-date">
Jan 2019 –<br>
Aug 2019
</div>

<div class="timeline-content">
<strong>Trainee Developer — nazdaqTechnologies Inc.</strong>
<p>Dhaka, Bangladesh</p>
<p>Assisted backend development using Spring Boot in a Linux server environment, implementing components for automated collection and processing of structured data.</p>
</div>

</div>

</div>

</div>

<div class="card glass">

<div class="card-title">
Education
</div>

<div class="timeline">

<div class="timeline-item">

<div class="timeline-date">
Sep 2019 –<br>
Dec 2020
</div>

<div class="timeline-content">
<strong>Master of Computer Science</strong>
<p>American International University-Bangladesh (AIUB) — deep learning / computer vision thesis.</p>
</div>

</div>

<div class="timeline-item">

<div class="timeline-date">
May 2014 –<br>
Oct 2018
</div>

<div class="timeline-content">
<strong>Bachelor of Computer Science and Engineering</strong>
<p>East West University — IoT monitoring thesis.</p>
</div>

</div>

</div>

</div>

<div class="grid-2">

<div class="small-card glass">

<div class="small-title">
Robotics & Autonomous Driving
</div>

<div class="small-text">

<strong><a href="/engineering/2026/09/25/Yahboom_Raspberry_Pi5_ROS_2_Robot.html">Raspberry Pi 5 ROS 2 Robot</a></strong><br>
Personal project. Traced the control path from the controller through Linux input, ROS 2 nodes, cmd_vel, the micro-ROS agent, and UART, and fixed a controller-node fault so the robot could be driven.<br><br>

<strong><a href="/engineering/2026/07/29/Autoware_Architecture_Flow.html">Autoware Architecture Study</a></strong><br>
Notes on the end-to-end flow from sensors to vehicle control.

</div>

</div>

<div class="small-card glass">

<div class="small-title">
Academic Projects
</div>

<div class="small-text">

<strong>Real-Time Grocery Product Detection System</strong><br>
Master’s Thesis, 2019 – 2020<br>
IoT edge-computing prototype using deep learning-based object detection and computer vision for real-time product recognition.<br><br>

<strong>Remote Kitchen Ingredients Monitoring System</strong><br>
Bachelor’s Thesis, 2017 – 2018<br>
IoT system combining sensing, data communication, and smartphone-based remote monitoring.

</div>

</div>

<div class="small-card glass">

<div class="small-title">
Publication
</div>

<div class="small-text">

<strong>Kitchen Grocery Items Monitoring System Based on Internet of Things</strong><br><br>

Mohammad Salah Uddin; Md. Daud Ali Khan; Md. Naim Khan<br>
International Journal of Computing and Network Technology, 7(2):47–52, May 2019<br>
DOI: <a href="https://doi.org/10.12785/ijcnt/070202">10.12785/ijcnt/070202</a>

</div>

</div>

<div class="small-card glass">

<div class="small-title">
Professional Development
</div>

<div class="small-text">

<strong>Learn Multithreading with Modern C++</strong><br><br>

Udemy, James Raynard — completed December 20, 2026

</div>

</div>

</div>

</div>

</div>
