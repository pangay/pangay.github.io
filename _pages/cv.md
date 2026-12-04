---
layout: academic
title: CV
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
description: "Aoyu Pang’s academic CV, including education, research experience, publications, and honors."
---

<header class="page-heading cv-heading">
  <div>
    <p class="eyebrow">Curriculum vitae</p>
    <h1>Aoyu Pang <span lang="zh-Hans">庞奥宇</span></h1>
    <p>Ph.D. student in Computer and Information Engineering · CUHK-Shenzhen</p>
    <div class="profile-links">
      <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>
      <a href="{{ site.author.googlescholar }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
    </div>
  </div>
  <button type="button" class="button" id="print-cv" hidden>Print / Save as PDF</button>
</header>

<script>
  const printButton = document.querySelector('#print-cv');
  printButton.hidden = false;
  printButton.addEventListener('click', () => window.print());
</script>

<section class="cv-section" aria-labelledby="education">
  <h2 id="education">Education</h2>
  <dl class="background-list">
    <div>
      <dt>Sep 2023–present</dt>
      <dd><strong>Ph.D. in Computer and Information Engineering</strong><br>The Chinese University of Hong Kong, Shenzhen<br>Advisor <a href="https://sse.cuhk.edu.cn/en/faculty/simonpun">Prof. Simon Pun</a></dd>
    </div>
    <div>
      <dt>Sep 2019–May 2023</dt>
      <dd><strong>B.Eng. in Automation</strong><br>Nanjing University of Aeronautics and Astronautics</dd>
    </div>
  </dl>
</section>

<section class="cv-section" aria-labelledby="research">
  <h2 id="research">Research interests</h2>
  <p>Reinforcement learning, intelligent transportation systems, foundation models for transportation, urban air mobility, and multi-agent coordination.</p>
</section>

<section class="cv-section" aria-labelledby="experience">
  <h2 id="experience">Research and teaching experience</h2>
  <dl class="background-list">
    <div>
      <dt>2025</dt>
      <dd><strong>Research intern, Nokia Bell Labs</strong><br>Paris-Saclay, France · Machine learning and optimization for communication networks.</dd>
    </div>
    <div>
      <dt>2025</dt>
      <dd><strong>Visiting student, LINCS</strong><br>Paris, France · <a href="https://www.lincs.fr/labs-life-on-june-2025/">Laboratory for Information, Networking and Communication Sciences</a>.</dd>
    </div>
    <div>
      <dt>Sep 2023–Dec 2024</dt>
      <dd><strong>Teaching assistant, CUHK-Shenzhen</strong><br>Mathematical Modeling, Machine Learning, and Intelligent Communications.</dd>
    </div>
    <div>
      <dt>Jun–Aug 2024</dt>
      <dd><strong>Visiting student, Xidian University</strong><br>State Key Laboratory of Integrated Services Networks, Xi’an · Hosted by Prof. Changle Li.</dd>
    </div>
    <div>
      <dt>Jun 2023–Aug 2024</dt>
      <dd><strong>Research assistant, National Key R&amp;D Program of China</strong><br>6G Omni-Scenario On-Demand Services Provisioning.</dd>
    </div>
  </dl>
</section>

<section class="cv-section" aria-labelledby="cv-publications">
  <h2 id="cv-publications">Selected publications</h2>
  {% for group in site.data.publication_groups %}
  {% assign papers = site.publications | where: 'category', group.id | sort: 'year' | reverse %}
  <h3>{{ group.title }}</h3>
  <ol class="cv-papers">
    {% for paper in papers %}
    <li>
      <p><strong><a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a></strong></p>
      <p>{{ paper.authors | escape | replace: 'Aoyu Pang', '<strong>Aoyu Pang</strong>' }}</p>
      <p><em>{{ paper.venue | escape }}</em>, {{ paper.year }}{% if paper.assessment %} · {{ paper.assessment }}{% endif %}</p>
      {% if paper.featured %}<p class="publication-summary">{{ paper.summary | escape }}</p>{% endif %}
    </li>
    {% endfor %}
  </ol>
  {% endfor %}
</section>

<section class="cv-section" aria-labelledby="honors">
  <h2 id="honors">Honors and awards</h2>
  <ul class="honors-list">
    <li>First Prize (first place), Pazhou Algorithm Competition, Regional Traffic Signal Coordination · 2025</li>
    <li>Second Prize, Tencent Kaiwu Global AI Competition, Intelligent Traffic Signal Scheduling · 2024 and 2025</li>
    <li>National Second Prize, China Undergraduate Mathematical Contest in Modeling · Top 2%</li>
    <li>National Second Prize, China Student Computer Design Competition · Top 5%</li>
    <li>Provincial Second Prize, National University Mathematics Competition · Top 20%</li>
    <li>Provincial Second Prize, National Student Electronic Design Competition · Top 30%</li>
    <li>Outstanding Graduate, 2023</li>
    <li>Outstanding Student Scholarship, 2020–2023</li>
  </ul>
</section>

<section class="cv-section" aria-labelledby="skills">
  <h2 id="skills">Skills and languages</h2>
  <p><strong>Programming</strong> · Python, MATLAB, C/C++</p>
  <p><strong>Languages</strong> · Mandarin Chinese (native), English (fluent)</p>
  <p><strong>Interests</strong> · Basketball, pool, badminton, table tennis, ultimate frisbee, skiing, cycling</p>
</section>
