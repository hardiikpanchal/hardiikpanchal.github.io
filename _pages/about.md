---
layout: single
permalink: /
title: ""
excerpt: "Hardik Panchal — Senior ML Research Engineer at Qualcomm"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<section class="hp-hero">
  <div class="hp-hero__eyebrow">
    <span class="hp-dot" aria-hidden="true"></span>
    Senior ML Research Engineer · Qualcomm, Bengaluru
  </div>
  <h1 class="hp-hero__title">Building Generative AI &amp; Agentic Systems for Silicon Design</h1>
  <p class="hp-hero__lead">
    I am <strong>Hardik Panchal</strong>, a Senior ML Research Engineer at <strong>Qualcomm</strong> applying machine learning, diffusion models, reinforcement learning, and agentic frameworks to Physical Design (EDA) challenges. I graduated from the <a href="https://www.iitb.ac.in/" target="_blank" rel="noopener noreferrer">Indian Institute of Technology Bombay</a> (2024) with a B.Tech. (Honours) in Electrical Engineering and a Minor in Computer Science &amp; Engineering (CGPA 9.02).
  </p>
  <div class="hp-hero__actions">
    <a class="hp-btn hp-btn--primary" href="{{ base_path }}/cv/">
      <i class="fas fa-file-pdf" aria-hidden="true"></i> View CV
    </a>
    <a class="hp-btn hp-btn--secondary" href="{{ base_path }}/projects/">
      <i class="fas fa-code-branch" aria-hidden="true"></i> Explore Projects
    </a>
    <a class="hp-btn hp-btn--ghost" href="{{ base_path }}/research/">
      <i class="fas fa-flask" aria-hidden="true"></i> Research &amp; Work
    </a>
  </div>
</section>

<section class="hp-stats" aria-label="Key highlights">
  <div class="hp-stat">
    <span class="hp-stat__value">Weeks → 1 Day</span>
    <span class="hp-stat__label">Macro placement iteration via deployed GenAI tool</span>
  </div>
  <div class="hp-stat">
    <span class="hp-stat__value">50%+</span>
    <span class="hp-stat__label">Subsystems covered (multimedia, GPU, modem)</span>
  </div>
  <div class="hp-stat">
    <span class="hp-stat__value">9.02 CGPA</span>
    <span class="hp-stat__label">IIT Bombay · Perfect 10 SPI in Sem 7 &amp; 8</span>
  </div>
  <div class="hp-stat">
    <span class="hp-stat__value">AIR 1542</span>
    <span class="hp-stat__label">IIT-JEE Advanced (0.15M candidates)</span>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Research Interests</h2>
  <div class="hp-chips">
    <span class="hp-chip">Machine Learning</span>
    <span class="hp-chip">Agentic Frameworks for EDA</span>
    <span class="hp-chip">Diffusion Models</span>
    <span class="hp-chip">Reinforcement Learning</span>
    <span class="hp-chip">Computer Vision</span>
  </div>
</section>

<section class="hp-section">
  <h2 class="hp-section__title">Awards &amp; Recognition</h2>
  <div class="hp-grid hp-grid--2">
    <div class="hp-card hp-award">
      <div class="hp-award__icon" aria-hidden="true"><i class="fas fa-award"></i></div>
      <div>
        <h3>Qualcomm Distinguished Solution</h3>
        <p>Selected for an Invention Disclosure (IDF) on post-training methods for macro placement.</p>
      </div>
    </div>
    <div class="hp-card hp-award">
      <div class="hp-award__icon" aria-hidden="true"><i class="fas fa-trophy"></i></div>
      <div>
        <h3>Qualcomm Impact Award</h3>
        <p>Recognized for engineering ML-driven solutions to complex Physical Design challenges.</p>
      </div>
    </div>
    <div class="hp-card hp-award">
      <div class="hp-award__icon" aria-hidden="true"><i class="fas fa-graduation-cap"></i></div>
      <div>
        <h3>Perfect 10 SPI · IIT Bombay</h3>
        <p>Achieved a 10.0 SPI across both 7th and 8th semesters with 54 credits completed.</p>
      </div>
    </div>
    <div class="hp-card hp-award">
      <div class="hp-award__icon" aria-hidden="true"><i class="fas fa-star"></i></div>
      <div>
        <h3>AIR 1542 · IIT-JEE Advanced</h3>
        <p>Ranked among the top candidates out of 0.15 million test takers across India.</p>
      </div>
    </div>
  </div>
</section>

<section class="hp-section">
  <div class="hp-section__head">
    <h2 class="hp-section__title">Selected Projects</h2>
    <a class="hp-link-more" href="{{ base_path }}/projects/">All projects <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
  </div>
  <div class="hp-grid hp-grid--3">
    {% assign sorted_projects = site.portfolio | sort: "order" %}
    {% for project in sorted_projects %}
      <article class="hp-card hp-project-mini">
        <div class="hp-project-mini__meta">
          <span class="hp-badge">{{ project.category }}</span>
        </div>
        <h3><a href="{{ base_path }}{{ project.url }}">{{ project.title }}</a></h3>
        <p>{{ project.excerpt }}</p>
        <div class="hp-project-mini__foot">
          {% if project.github_url %}
            <a href="{{ project.github_url }}" target="_blank" rel="noopener noreferrer" class="hp-inline-link">
              <i class="fab fa-github" aria-hidden="true"></i> Code
            </a>
          {% endif %}
          <a href="{{ base_path }}{{ project.url }}" class="hp-inline-link">
            Details <i class="fas fa-chevron-right" aria-hidden="true"></i>
          </a>
        </div>
      </article>
    {% endfor %}
  </div>
</section>
