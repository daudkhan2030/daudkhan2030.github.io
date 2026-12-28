---
title: "About"
layout: splash
permalink: /about/
author_profile: false
classes: wide
---

<style>

/* =========================
   PAGE
========================= */

.page,
.page__content{
  max-width:100% !important;
}

body{
  background:
    radial-gradient(circle at top left, rgba(59,130,246,0.18), transparent 28%),
    radial-gradient(circle at bottom right, rgba(168,85,247,0.16), transparent 28%),
    #06101f;
  color:white;
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
}

/* =========================
   LAYOUT
========================= */

.about-container{
  display:grid;
  grid-template-columns:320px minmax(0,1fr);
  gap:28px;
  align-items:start;
  margin-top:20px;
  width:100%;
}

/* =========================
   GLASS CARD
========================= */

.glass{
  background:rgba(255,255,255,0.06);
  border:1px solid rgba(255,255,255,0.08);
  border-radius:28px;
  backdrop-filter:blur(18px);
  -webkit-backdrop-filter:blur(18px);
  box-shadow:
    0 10px 40px rgba(0,0,0,0.35),
    inset 0 1px 0 rgba(255,255,255,0.05);
}

/* =========================
   SIDEBAR
========================= */

.sidebar{
  padding:34px 28px;
  position:relative;
  width:100%;
  min-width:280px;
  box-sizing:border-box;
  overflow:visible;
  height:auto;
}

.name{
  font-size:2.25rem;
  font-weight:800;
  color:white;
  line-height:1.1;
  letter-spacing:-0.5px;
  white-space:normal;
}

.role{
  margin-top:12px;
  color:#5cc8ff;
  font-size:1rem;
  font-weight:600;
  line-height:1.6;
}

.summary{
  margin-top:28px;
  color:#d7e7ff;
  line-height:2;
  font-size:1rem;
}

.sidebar-divider{
  height:1px;
  background:rgba(255,255,255,0.08);
  margin:28px 0;
}

.sidebar-title{
  color:#5cc8ff;
  font-size:0.9rem;
  font-weight:700;
  letter-spacing:1px;
  margin-bottom:18px;
  text-transform:uppercase;
}

/* =========================
   TAGS
========================= */

.tags{
  display:flex;
  flex-wrap:wrap;
  gap:10px;
}

.tag{
  padding:9px 14px;
  border-radius:999px;
  background:rgba(255,255,255,0.07);
  border:1px solid rgba(255,255,255,0.08);
  color:#eaf4ff;
  font-size:0.84rem;
  line-height:1;
}

/* =========================
   MAIN
========================= */

.main{
  display:flex;
  flex-direction:column;
  gap:28px;
}

/* =========================
   HERO
========================= */

.hero-card{
  padding:42px;
}

.hero-title{
  font-size:3rem;
  font-weight:800;
  line-height:1.2;
  margin-bottom:26px;
  color:white;
  letter-spacing:-1px;
}

.hero-text{
  font-size:1.08rem;
  line-height:2;
  color:#d7e7ff;
}

.highlight{
  color:#59c7ff;
  font-weight:700;
}

/* =========================
   CONTENT SECTIONS
========================= */

.content-card{
  padding:40px;
}

.section-title{
  font-size:2rem;
  font-weight:800;
  margin-bottom:28px;
  color:white;
}

.content-text{
  color:#d7e7ff;
  line-height:2;
  font-size:1.03rem;
}

.content-text p{
  margin-bottom:24px;
}

.feature-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:24px;
  margin-top:24px;
}

.feature-card{
  padding:28px;
  border-radius:22px;
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(255,255,255,0.06);
}

.feature-title{
  color:white;
  font-size:1.2rem;
  font-weight:700;
  margin-bottom:16px;
}

.feature-list{
  color:#d7e7ff;
  line-height:2;
  padding-left:18px;
}

/* =========================
   TIMELINE
========================= */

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

.timeline-heading{
  color:#5cc8ff;
  font-size:1.2rem;
  font-weight:700;
  margin:8px 0 22px;
}

.timeline-more{
  color:#d7e7ff;
}

/* =========================
   MOBILE
========================= */

@media(max-width:1200px){

  .about-container{
    grid-template-columns:1fr;
  }

  .sidebar{
    position:relative;
    top:0;
  }

  .hero-title{
    font-size:2.3rem;
  }

}

@media(max-width:768px){

  .hero-card,
  .content-card{
    padding:28px;
  }

  .hero-title{
    font-size:1.9rem;
    line-height:1.4;
  }

  .name{
    white-space:normal;
    font-size:1.8rem;
  }

  .feature-grid{
    grid-template-columns:1fr;
  }

  .timeline:before,
  .timeline-content:before{
    display:none;
  }

  .timeline-item{
    grid-template-columns:1fr;
    gap:8px;
  }

  .timeline-content{
    padding-left:0;
  }

}

</style>

<div class="about-container">

<!-- SIDEBAR -->

<div class="sidebar glass">

<div class="name">
Khan Md Daud Ali
</div>

<div class="role">
Software Development Engineer<br>
(C++ / Robotics System Integration)
</div>

<div class="summary">

Software Development Engineer with 4+ years of production C++ development and system integration experience on large-scale industrial manufacturing equipment.

</div>

<div class="sidebar-divider"></div>

<div class="sidebar-title">
Focus Areas
</div>

<div class="tags">

<div class="tag">C++</div>
<div class="tag">System Integration</div>
<div class="tag">Middleware Integration</div>
<div class="tag">SILS</div>
<div class="tag">Runtime Debugging</div>
<div class="tag">Log / Trace Analysis</div>
<div class="tag">Root-Cause Analysis</div>
<div class="tag">Detailed Design</div>
<div class="tag">Technical Documentation</div>

</div>

<div class="sidebar-divider"></div>

<div class="sidebar-title">
Interests
</div>

<div class="tags">

<div class="tag">Autonomous Driving</div>
<div class="tag">Robotics</div>
<div class="tag">Autoware</div>
<div class="tag">ROS 2 / micro-ROS</div>
<div class="tag">Ubuntu Linux</div>
<div class="tag">Object Detection</div>

</div>

</div>

<!-- MAIN -->

<div class="main">

<div class="hero-card glass">

<div class="hero-title">
Integrating C++ Software with Real Machines
</div>

<div class="hero-text">

I develop C++ application software for <span class="highlight">large-scale SMT (Surface Mount Technology) manufacturing equipment</span>, on an established production codebase that works closely with middleware and hardware.

I am now applying the same approach to <span class="highlight">robotics and autonomous driving</span>, through personal ROS 2 projects on Linux and by studying Autoware.

</div>

</div>

<div class="content-card glass">

<div class="section-title">
Career Timeline
</div>

<div class="timeline-heading">
Work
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
</div>

</div>

</div>

<div class="timeline-heading">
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

<div class="timeline-more">
Full details are on the <a href="/cv/">Work / Experience</a> page.
</div>

</div>

<div class="content-card glass">

<div class="section-title">
Engineering Background
</div>

<div class="content-text">

<p>
For more than four years I have worked on production C++ software for industrial equipment, from requirements clarification and detailed design to implementation, simulation-based (SILS) verification, and system integration with middleware and hardware-related interfaces.
</p>

<p>
When something goes wrong, I follow logs and traces through a large existing codebase to find the root cause. I clarify specifications and solve system-level issues together with software, middleware, and hardware teams in Japan.
</p>

<p>
In my own time I work with Ubuntu Linux, ROS 2, and micro-ROS. On my <a href="/engineering/2026/09/25/Yahboom_Raspberry_Pi5_ROS_2_Robot.html">Raspberry Pi 5 robot</a> I traced the control path from the controller to the UART link and fixed a controller-node fault. I also study the <a href="/engineering/2026/07/29/Autoware_Architecture_Flow.html">Autoware architecture</a>. My master’s research was on deep learning-based object detection for real-time edge systems.
</p>

</div>

<div class="feature-grid">

<div class="feature-card">

<div class="feature-title">
Core Engineering Areas
</div>

<ul class="feature-list">
<li>Production C++ development on large existing codebases</li>
<li>Integration across software, middleware, and hardware interfaces</li>
<li>Simulation-based (SILS) verification and unit testing</li>
<li>Log and trace analysis, debugging, and root-cause analysis</li>
<li>Requirements analysis and detailed design</li>
<li>Technical documentation and standardization</li>
</ul>

</div>

<div class="feature-card">

<div class="feature-title">
Current Focus
</div>

<ul class="feature-list">
<li>ROS 2 and micro-ROS on a physical robot</li>
<li>Autoware architecture and open-source code</li>
<li>Software development on Ubuntu Linux</li>
<li>C++ multithreading and concurrency</li>
</ul>

</div>

</div>

</div>

<div class="content-card glass">

<div class="section-title">
What I Am Looking For
</div>

<div class="content-text">

I am interested in system integration for autonomous vehicles and robots, where software, sensors, compute hardware, and control have to work together on a physical machine.

I want to apply my industrial C++ development and system integration experience to autonomous driving and robotics software engineering.

This site is a record of my engineering work and learning. I write up debugging cases, setup steps, and architecture notes so that others can follow and reuse them.

</div>

</div>

</div>

</div>
