---
layout: default
title: Sangyeon Cho
permalink: /
---
<section class="intro" id="top" aria-labelledby="intro-title">
  <div class="shell intro-grid">
    <div class="intro-main">
      <h1 id="intro-title">{{ site.title | escape }}</h1>
      <p class="role">
        I am a Ph.D. student in Data Science at
        <a href="https://gsds.snu.ac.kr/" target="_blank" rel="noopener">Seoul National University</a> (SNU), advised by
        <a href="https://www.sanghacklee.me/" target="_blank" rel="noopener">Prof. Sanghack Lee</a> in the Causality Lab.
        I received my master’s degree in Data Science and my bachelor’s degree in Economics from SNU.
        {% if site.cv_url and site.cv_url != empty %}<a href="{{ site.cv_url | escape }}" target="_blank" rel="noopener">[CV]</a>{% endif %}
      </p>
      <p class="contact">
        <span class="contact-label">Contact</span>
        <span class="contact-email">{{ site.email | escape }}</span>
        <span class="contact-email">{{ site.academic_email | escape }}</span>
        {% if site.linkedin_url and site.linkedin_url != empty %}
        <span class="contact-links">
          {% if site.linkedin_url and site.linkedin_url != empty %}<a href="{{ site.linkedin_url | escape }}" target="_blank" rel="noopener" aria-label="LinkedIn profile"><svg width="20" height="20" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><use href="{{ '/assets/minima-social-icons.svg#linkedin' | relative_url }}"></use></svg></a>{% endif %}
        </span>
        {% endif %}
      </p>
    </div>
    {% if site.portrait and site.portrait != empty %}
    <aside class="intro-aside">
      <div class="portrait">
        <img src="{{ site.portrait | relative_url }}" alt="Portrait of {{ site.title | escape }}" width="200" height="200">
      </div>
    </aside>
    {% endif %}
  </div>
</section>

<section class="band" id="research-interests" aria-labelledby="research-interests-title">
  <div class="shell">
    <h2 id="research-interests-title">Research interests</h2>
    <p>My research interests lie in causal inference and uncertainty quantification for reliable decision-making. I focus on two questions: how uncertain a causal estimate is, and how much it rests on assumptions that the data alone cannot verify, such as the absence of unmeasured confounding. I approach the first through conformal prediction and the second through sensitivity analysis. Ultimately, I aim to help bridge the gap between theory and real-world applications in domains such as epidemiology, finance, and public policy.</p>
    <p>Keywords: {{ site.research_interests | join: ', ' | escape }}</p>
  </div>
</section>

<section class="band" id="news" aria-labelledby="news-title">
  <div class="shell">
    <h2 id="news-title">News</h2>
    <ol class="records" aria-label="News">
      <li class="record">
        <time class="record-date" datetime="2026-09">Sep 2026</time>
        <div class="record-copy"><h3>Our paper on decomposing conformal uncertainty has been accepted to NeurIPS 2026!</h3></div>
      </li>
      <li class="record">
        <time class="record-date" datetime="2026-09">Sep 2026</time>
        <div class="record-copy"><h3>I began my Ph.D. in Data Science at Seoul National University.</h3></div>
      </li>
      <li class="record">
        <time class="record-date" datetime="2026-08">Aug 2026</time>
        <div class="record-copy">
          <h3>I completed my Master of Data Science at SNU—many thanks to my advisor, Professor Sanghack Lee, and all my collaborators!</h3>
        </div>
      </li>
      <li class="record">
        <time class="record-date" datetime="2026-07">Jul 2026</time>
        <div class="record-copy"><h3>I gave a spotlight talk on our work at the EIML workshop at ICML 2026!</h3></div>
      </li>
    </ol>
  </div>
</section>

<section class="band" id="education" aria-labelledby="education-title">
  <div class="shell">
    <h2 id="education-title">Education</h2>
    <ol class="records" aria-label="Education">
      <li class="record">
        <span class="record-date">Sep 2026–Present</span>
        <div class="record-copy"><h3>Ph.D. in Data Science</h3><p>Seoul National University</p></div>
      </li>
      <li class="record">
        <span class="record-date">Aug 2026</span>
        <div class="record-copy"><h3>Master of Data Science</h3><p>Seoul National University</p></div>
      </li>
      <li class="record">
        <span class="record-date">Aug 2024</span>
        <div class="record-copy"><h3>B.A. in Economics</h3><p>Seoul National University</p></div>
      </li>
    </ol>
  </div>
</section>

<section class="band" id="works" aria-labelledby="works-title">
  <div class="shell">
    <h2 id="works-title">Works</h2>
    <ol class="records" aria-label="Works">
      <li class="record">
        <span class="record-date">NeurIPS 2026</span>
        <div class="record-copy">
          <h3>Decomposing Conformal Uncertainty: Calibration- and Instance-Driven Feature Attribution</h3>
          <p><strong>Sangyeon Cho</strong>*, Minyoung Cho*, Jungsoo Kim*, Sujeong Oh, and Sanghack Lee† · In <em>Advances in Neural Information Processing Systems (NeurIPS 2026)</em> · <a href="https://openreview.net/forum?id=lZavBaxJ68" target="_blank" rel="noopener">[Paper]</a> <a href="https://github.com/snu-causality-lab/CP-SHAP" target="_blank" rel="noopener">[Code]</a></p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">ICML 2026 (WS)</span>
        <div class="record-copy">
          <h3>A Tale of Two Uncertainties: Global–Local Attribution for Conformal Prediction</h3>
          <p><strong>Sangyeon Cho</strong>*, Minyoung Cho*, Jungsoo Kim*, Sujeong Oh, and Sanghack Lee† · 2nd Workshop on Epistemic Intelligence in Machine Learning (EIML), non-archival · Spotlight talk</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">Under review</span>
        <div class="record-copy">
          <h3>OPERA-S: Preventing Error Amplification in Ensemble Off-Policy Evaluation</h3>
          <p>Hyunwoo Kim, Gyeongchan Han, Bogeun Kim, Serjin Kim, <strong>Sangyeon Cho</strong>, Junha Ham, Jaehyeok Shin, and Sanghack Lee†</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">In progress</span>
        <div class="record-copy">
          <h3>Conformal Meta-learner for Individual Treatment Effects under Unmeasured Confounding</h3>
          <p>Jaeho Jeong, <strong>Sangyeon Cho</strong>, Ji Won Bae, and Sanghack Lee†</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">Master’s thesis</span>
        <div class="record-copy">
          <h3>Conformal Prediction for Individual Treatment Effects under Time-Varying Treatment Strategies</h3>
          <p><strong>Sangyeon Cho</strong> · Seoul National University, 2026</p>
        </div>
      </li>
    </ol>
    <p class="note">* Equal contribution. † Corresponding author.</p>
    <p class="note">Academic service: Reviewer, Conference on Neural Information Processing Systems (NeurIPS), 2026</p>
  </div>
</section>

<section class="band" id="research-projects" aria-labelledby="research-projects-title">
  <div class="shell">
    <h2 id="research-projects-title">Research projects</h2>
    <ol class="records" aria-label="Research projects">
      <li class="record">
        <span class="record-date">2026–Present</span>
        <div class="record-copy">
          <h3>Causal Inference–Based Policy Optimization for Determining Unsecured Personal Loan Terms</h3>
          <p>AFINIT · Project Team Lead</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">2026–Present</span>
        <div class="record-copy">
          <h3>AI Platform for Predicting Drug Efficacy and Side Effects from Integrated Medical and Multi-omics Data</h3>
          <p>Ministry of Food and Drug Safety</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">2025–2026</span>
        <div class="record-copy">
          <h3>Advancing Credit Decision Making</h3>
          <p>Industry–academia collaboration, AFINIT</p>
          <p>Led the project team and contributed to methodology and experiments. Outputs include the OPERA-S manuscript and Korean and corresponding PCT patent applications, with contributions as a co-inventor.</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">2025</span>
        <div class="record-copy">
          <h3>Metabolomic Big Data Analysis</h3>
          <p>Ministry of Food and Drug Safety</p>
          <p>Analyzed Korean cohort multi-omics data using causal inference, uncertainty quantification, and explainability, contributing to a co-first-authored paper on decomposing conformal uncertainty.</p>
        </div>
      </li>
      <li class="record">
        <span class="record-date">2023–2024</span>
        <div class="record-copy">
          <h3>Causal Structure and Effect Analysis of South Korea’s Low Birth Rate Policy Based on Structural Causal Models</h3>
          <p>Undergraduate research, Causality Lab</p>
          <p>Excellence Award, Research Idea Track, 2024 Center for Social value Enhancement Studies Competition</p>
        </div>
      </li>
    </ol>
  </div>
</section>

{% comment %}Temporarily hidden at the owner's request on 2026-09-21; keep the content for restoration.{% endcomment %}
{% comment %}
<section class="band" id="hobbies" aria-labelledby="hobbies-title">
  <div class="shell">
    <h2 id="hobbies-title">Hobbies</h2>
    <ul class="interests">
      <li><h3>Calligraphy</h3></li>
      <li><h3>Piano</h3></li>
      <li><h3>Baseball</h3></li>
    </ul>
  </div>
</section>
{% endcomment %}
