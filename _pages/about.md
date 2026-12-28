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

Software Development Engineer with 4+ years of production C++ development experience on large-scale industrial manufacturing equipment software.

</div>

<div class="sidebar-divider"></div>

<div class="sidebar-title">
Focus Areas
</div>

<div class="tags">

<div class="tag">C++</div>
<div class="tag">C</div>
<div class="tag">System Integration</div>
<div class="tag">Detailed Design</div>
<div class="tag">Unit Testing</div>
<div class="tag">SILS</div>
<div class="tag">Runtime Debugging</div>
<div class="tag">Trace Analysis</div>
<div class="tag">Root-Cause Analysis</div>

</div>

<div class="sidebar-divider"></div>

<div class="sidebar-title">
Interests
</div>

<div class="tags">

<div class="tag">Autonomous Driving</div>
<div class="tag">Robotics</div>
<div class="tag">ROS 2 / micro-ROS</div>
<div class="tag">Autoware</div>
<div class="tag">Ubuntu Linux</div>
<div class="tag">Computer Vision</div>

</div>

</div>

<!-- MAIN -->

<div class="main">

<div class="hero-card glass">

<div class="hero-title">
Understanding How Real-Time Systems Behave at Runtime
</div>

<div class="hero-text">

I currently work on <span class="highlight">large-scale SMT (Surface Mount Technology) systems</span>, where I develop, debug, and verify C++ application software on an established production codebase.

My work covers requirements clarification, detailed design, implementation, unit testing, SILS validation, root-cause analysis, and system integration with middleware and hardware-related interfaces.

</div>

</div>

<div class="content-card glass">

<div class="section-title">
Engineering Background
</div>

<div class="content-text">

<p>
I have 4+ years of production C++ development experience on industrial SMT manufacturing equipment software, across the complete software development lifecycle.
</p>

<p>
I am used to understanding complex existing codebases, investigating system behavior, and delivering reliable software changes for precision industrial equipment.
</p>

<p>
My academic research was in deep learning-based object detection and computer vision for real-time edge systems. I am also learning Ubuntu Linux, ROS 2, and micro-ROS through personal robotics projects, and studying the Autoware open-source ecosystem.
</p>

</div>

<div class="feature-grid">

<div class="feature-card">

<div class="feature-title">
Core Engineering Areas
</div>

<ul class="feature-list">
<li>Production C++ development and maintenance</li>
<li>Requirements analysis and detailed design</li>
<li>Unit testing and SILS verification</li>
<li>Runtime debugging, trace analysis, and root-cause analysis</li>
<li>Middleware and hardware-interface integration</li>
<li>Event-driven and state-based control logic</li>
</ul>

</div>

<div class="feature-card">

<div class="feature-title">
Current Focus
</div>

<ul class="feature-list">
<li>ROS 2 and micro-ROS robotics projects</li>
<li>Autoware architecture study</li>
<li>Ubuntu Linux development</li>
<li>C++ multithreading and concurrency</li>
</ul>

</div>

</div>

</div>

<div class="content-card glass">

<div class="section-title">
Engineering Philosophy
</div>

<div class="content-text">

I am particularly interested in roles where system reliability depends on understanding how components behave together at runtime — not only at the code level, but across the broader interaction between software, sensors, control systems, and hardware environments.

This site serves as a structured record of my engineering work and learning. I document debugging cases, testing strategies, architectural insights, and runtime behavior analysis with an emphasis on clarity, reproducibility, and long-term maintainability.

I am seeking to apply my industrial C++ development, system integration, and verification experience to autonomous driving and robotics software engineering.

</div>

</div>

</div>

</div>
