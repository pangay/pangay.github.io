---
layout: academic
permalink: /
author_profile: false
description: "Aoyu Pang is a Ph.D. student at CUHK-Shenzhen studying reinforcement learning, traffic signal control, and urban air mobility."
---

<section class="profile" aria-labelledby="profile-title">
  <div class="profile-copy">
    <p class="eyebrow">Ph.D. student at CUHK-Shenzhen</p>
    <h1 id="profile-title">Aoyu Pang <span lang="zh-Hans">庞奥宇</span></h1>
    <p class="profile-lead">I study how transportation systems can make reliable decisions when information is delayed, incomplete, or unfamiliar.</p>
    <p>I am a Ph.D. student in Computer and Information Engineering at <a href="https://www.cuhk.edu.cn/en">The Chinese University of Hong Kong, Shenzhen</a>, advised by <a href="https://sse.cuhk.edu.cn/en/faculty/simonpun">Prof. Simon Pun</a>. My work combines reinforcement learning with language and vision-language models for traffic signal control, and studies how to coordinate ground transport with on-demand air taxis.</p>
    <div class="profile-links">
      <a class="button" href="{{ '/cv/' | relative_url }}">View CV</a>
      <a href="{{ site.author.googlescholar }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="mailto:{{ site.author.email }}">Email</a>
    </div>
  </div>
  {% if site.author.avatar %}
    <img class="portrait" src="{{ site.author.avatar | relative_url }}" alt="Aoyu Pang" fetchpriority="high">
  {% endif %}
</section>

<section class="home-section" aria-labelledby="selected-heading">
  <div class="section-heading">
    <h2 id="selected-heading">Selected publications</h2>
    <a href="{{ '/papers/' | relative_url }}">View publications</a>
  </div>
  {% assign featured = site.publications | where_exp: 'paper', 'paper.featured != nil' | sort: 'featured' %}
  {% for paper in featured %}
    {% include academic-paper.html paper=paper %}
  {% endfor %}
</section>

<section class="home-section" aria-labelledby="projects-heading">
  <div class="section-heading">
    <h2 id="projects-heading">Open-source projects</h2>
    <a href="{{ '/projects/' | relative_url }}">View projects</a>
  </div>
  {% include academic-projects.html limit=3 %}
</section>

<section class="home-section" aria-labelledby="background-heading">
  <div class="section-heading">
    <h2 id="background-heading">Academic background</h2>
  </div>
  <dl class="background-list">
    <div><dt>2023–present</dt><dd><strong>Ph.D. in Computer and Information Engineering</strong><br>The Chinese University of Hong Kong, Shenzhen</dd></div>
    <div><dt>2025</dt><dd><strong>Research internship, Nokia Bell Labs</strong><br>Machine learning for communication networks, Paris-Saclay</dd></div>
    <div><dt>2019–2023</dt><dd><strong>B.Eng. in Automation</strong><br>Nanjing University of Aeronautics and Astronautics</dd></div>
  </dl>
</section>
