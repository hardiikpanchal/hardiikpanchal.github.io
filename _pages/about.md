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
  <h1 class="hp-hero__title">About Me</h1>
  <p class="hp-hero__lead">
    I'm a Machine Learning Research Engineer at Qualcomm, where I work on bringing cutting-edge ML research into practical engineering applications. My work focuses on exploring how AI can address complex challenges in semiconductor design, with contributions spanning foundational models, Generative AI, and intelligent automation. I've had the opportunity to build and deploy ML-driven solutions that significantly accelerate engineering workflows, with my contributions recognized through a Qualcomm Distinguished Solution for an Invention Disclosure (IDF) and the Qualcomm Impact Award.
  </p>
  <p class="hp-hero__lead">
    I'm driven by curiosity, enjoy exploring ideas at the intersection of research and engineering, and am particularly excited by the evolving possibilities of AI and its potential to solve problems that were previously difficult to tackle.
  </p>
  <div class="hp-hero__actions">
    <a class="hp-btn hp-btn--primary" href="{{ base_path }}/cv/">
      <i class="fas fa-file-pdf" aria-hidden="true"></i> View CV
    </a>
    <a class="hp-btn hp-btn--secondary" href="{{ base_path }}/projects/">
      <i class="fas fa-code-branch" aria-hidden="true"></i> Explore Projects
    </a>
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
