---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="hp-cv-toolbar">
  <div class="hp-cv-toolbar__meta">
    <span class="hp-badge">Updated Dec 2026</span>
    <span>1-page ML &amp; Physical Design Resume (PDF)</span>
  </div>
  <div class="hp-cv-toolbar__actions">
    <a class="hp-btn hp-btn--primary hp-btn--sm" href="{{ base_path }}/files/Curriculum_Vitae.pdf" download="Hardik_Panchal_CV.pdf">
      <i class="fas fa-download" aria-hidden="true"></i> Download PDF
    </a>
    <a class="hp-btn hp-btn--ghost hp-btn--sm" href="{{ base_path }}/files/Curriculum_Vitae.pdf" target="_blank" rel="noopener noreferrer">
      <i class="fas fa-external-link-alt" aria-hidden="true"></i> Open in New Tab
    </a>
  </div>
</div>

<div class="hp-pdf-frame">
  <iframe src="{{ base_path }}/files/Curriculum_Vitae.pdf#view=FitH" title="Hardik Panchal Curriculum Vitae">
    <p>Your browser cannot display the embedded PDF. You can <a href="{{ base_path }}/files/Curriculum_Vitae.pdf">download the CV here</a>.</p>
  </iframe>
</div>

<section class="hp-section">
  <h2 class="hp-section__title">Research Interests</h2>
  <div class="hp-chips">
    <span class="hp-chip">Machine Learning</span>
    <span class="hp-chip">Agentic Frameworks for EDA</span>
    <span class="hp-chip">Computer Vision</span>
    <span class="hp-chip">Reinforcement Learning</span>
    <span class="hp-chip">Diffusion Models</span>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Education</h2>
  <div class="hp-card hp-edu-card">
    <div class="hp-timeline__header">
      <div>
        <h3>Indian Institute of Technology Bombay</h3>
        <p class="hp-edu-card__deg">B.Tech. with Honours in Electrical Engineering · Minor in Computer Science &amp; Engineering</p>
      </div>
      <div class="hp-edu-card__right">
        <span class="hp-date-pill">2020 – 2024</span>
        <span class="hp-highlight">CGPA: 9.02</span>
      </div>
    </div>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Awards &amp; Achievements</h2>
  <div class="hp-card">
    <ul class="hp-list hp-list--spaced">
      <li>Selected as a <strong>Qualcomm Distinguished Solution</strong> for an <strong>Invention Disclosure (IDF)</strong> on post-training methods for macro placement.</li>
      <li>Received the <strong>Qualcomm Impact Award</strong> for engineering ML-driven solutions to complex Physical Design challenges.</li>
      <li>Achieved a perfect <strong>10 SPI</strong> during the 7th and 8th semesters at IIT Bombay with 54 credits.</li>
      <li>Secured <strong>AIR 1542</strong> in the <em>IIT-JEE Advanced</em> examination among <strong>0.15 million</strong> candidates across India.</li>
    </ul>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Professional Experience</h2>
  <div class="hp-timeline">
    <div class="hp-timeline__item">
      <div class="hp-timeline__marker" aria-hidden="true"></div>
      <div class="hp-timeline__content hp-card">
        <div class="hp-timeline__header">
          <div>
            <h3>Senior ML Research Engineer</h3>
            <div class="hp-timeline__org">Qualcomm</div>
          </div>
          <span class="hp-date-pill">Jul '24 – Present</span>
        </div>
        <p class="hp-timeline__summary">Working on diverse Physical Design challenges through Machine Learning solutions.</p>
        <ul class="hp-list">
          <li>Deployed a production-grade GenAI automation tool to reduce the Physical Design (PD) macro placement stage iteration time from multiple weeks to a single day by targeting more than 50% of subsystems spanning multimedia, GPU, and modem.</li>
          <li>Generated and gathered data from all taped-out chips to train a foundational model from scratch on an in-house GPU stack.</li>
          <li>Developed data engineering methods to post-train this model to achieve maximum coverage on unseen subsystems.</li>
          <li>Enhanced transformer-based diffusion models through intelligent priors and data engineering techniques, providing contextual information that aligns generated placements with designer intuition and improves PnR convergence.</li>
          <li>Developed a deep learning framework to predict ECO-mode dynamic IR drop for cells by leveraging historical RedHawk dynamic IR simulation data, eliminating redundant signoff simulations and accelerating design iterations.</li>
          <li>Created Agentic applications to fix timing and congestion problems in the PnR stage via root-cause analysis.</li>
        </ul>
      </div>
    </div>

    <div class="hp-timeline__item">
      <div class="hp-timeline__marker" aria-hidden="true"></div>
      <div class="hp-timeline__content hp-card">
        <div class="hp-timeline__header">
          <div>
            <h3>Physical Design Intern</h3>
            <div class="hp-timeline__org">Qualcomm</div>
          </div>
          <span class="hp-date-pill">May – Jul '23</span>
        </div>
        <p class="hp-timeline__summary">Developed an RL-based framework to automatically generate optimal macro placement.</p>
        <ul class="hp-list">
          <li>Implemented Q-learning-based macro placer algorithm to get optimal placement in a 2D grid for same-sized macros.</li>
          <li>Integrated congestion and wire-length-based feedback with the RL pipeline to provide a reward at each iteration.</li>
          <li>Executed the entire Physical Design (PD) flow on a small netlist, including floorplan, CTS, and routing in Innovus.</li>
        </ul>
      </div>
    </div>

    <div class="hp-timeline__item">
      <div class="hp-timeline__marker" aria-hidden="true"></div>
      <div class="hp-timeline__content hp-card">
        <div class="hp-timeline__header">
          <div>
            <h3>Computer Vision and AI Intern</h3>
            <div class="hp-timeline__org">Assert AI</div>
          </div>
          <span class="hp-date-pill">Jun – Jul '22</span>
        </div>
        <p class="hp-timeline__summary">Developed an ML model to predict emotions from face landmarks.</p>
        <ul class="hp-list">
          <li>Estimated 33 body landmarks via MediaPipe to enable fast, real-time tracking across 7+ pose and activity use-cases.</li>
          <li>Utilized MediaPipe Face Mesh to predict emotions from 468 3D facial landmarks with 84.72% accuracy.</li>
          <li>Deployed custom YOLO surveillance models with multi-stream RTSP on NVIDIA Jetson via DeepStream SDK.</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Technical Projects</h2>
  <div class="hp-grid hp-grid--3">
    {% assign sorted_projects = site.portfolio | sort: "order" %}
    {% for project in sorted_projects %}
      <div class="hp-card hp-project-mini">
        <div class="hp-project-mini__meta">
          <span class="hp-badge">{{ project.category }}</span>
        </div>
        <h3><a href="{{ base_path }}{{ project.url }}">{{ project.title }}</a></h3>
        <p>{{ project.excerpt }}</p>
        <div class="hp-project-mini__foot">
          {% if project.github_url %}
            <a href="{{ project.github_url }}" target="_blank" rel="noopener noreferrer" class="hp-inline-link">
              <i class="fab fa-github" aria-hidden="true"></i> GitHub
            </a>
          {% endif %}
          <a href="{{ base_path }}{{ project.url }}" class="hp-inline-link">Details <i class="fas fa-chevron-right" aria-hidden="true"></i></a>
        </div>
      </div>
    {% endfor %}
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Positions of Responsibility</h2>
  <div class="hp-grid hp-grid--2">
    <div class="hp-card">
      <div class="hp-card__kicker">Department of Electrical Engineering · IIT Bombay</div>
      <h3>Department Academic Mentor (DAMP)</h3>
      <ul class="hp-list">
        <li>Part of a <strong>46-member</strong> DAMP team selected from <strong>200+</strong> applicants based on extensive interviews and peer reviews.</li>
        <li>Mentored <strong>12 sophomores</strong> on academics, time management, and extra-curricular endeavors.</li>
      </ul>
    </div>
    <div class="hp-card">
      <div class="hp-card__kicker">Analytics Club · IIT Bombay</div>
      <h3>Winter in Data Science (WiDS) Mentor</h3>
      <ul class="hp-list">
        <li>Mentored <strong>10 students</strong> for a Data Science and Computer Vision project: <em>Sudoku Solver</em>.</li>
        <li>Articulated a beginner-friendly roadmap for Deep Learning and CV with hands-on practice assignments.</li>
      </ul>
    </div>
  </div>
</section>
