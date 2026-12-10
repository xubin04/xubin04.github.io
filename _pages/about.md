---
permalink: /
title: ""
excerpt: "Master's student in the MAIR program at CUHK-Shenzhen, researching efficient AI."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<div id="about-me">
<p class="about-updated">Last updated: 7 December 2026</p>

<p>I am a master's student in the MAIR program at <strong><a href="https://www.cuhk.edu.cn/en">The Chinese University of Hong Kong, Shenzhen (CUHK-Shenzhen)</a></strong>. I conduct research under the guidance of <strong><a href="https://wangbo-zhao.github.io/">Wangbo Zhao</a></strong> and <strong><a href="https://lancezpf.github.io/">Pengfei Zhou</a></strong>.</p>

<p>My research focuses on <strong>efficient AI</strong>, exploring how to build more capable AI systems under limited computational budgets. I am particularly interested in <strong>efficient attention mechanisms</strong>, <strong>speculative decoding</strong>, and <strong>low-bit training</strong>. My long-term goal is to <strong>advance the frontier of intelligence per unit of compute</strong>.</p>

<p>Previously, I received my B.S. in Artificial Intelligence from the School of Software at <strong><a href="https://www.sdu.edu.cn/">Shandong University</a></strong> in June 2026.</p>
</div>

# News
{: #news .section-title .section-title-news}

<div class="news-scroll-container" tabindex="0" role="region" aria-label="Latest news">
<ul class="news-list">
<li><span class="news-date">2026.11</span><span class="news-text">🚀 Our paper introducing <a href="https://arxiv.org/abs/2611.38800">AAAWorld</a>, a benchmark that uses human gameplay evaluations to assess AI-generated games, is available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2611.38800">PDF</a> · <a href="https://bench.cardinal-agi.com/aaaworld">Project</a></span></span></li>
<li><span class="news-date">2026.10</span><span class="news-text">🚀 My first-author paper, <a href="https://arxiv.org/abs/2610.39663">AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers</a>, is now available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2610.39663">PDF</a> · <a href="https://infrec-cardinal.github.io/AB-Attention/">Project</a> · <a href="https://github.com/InfRec-Cardinal/AB-Attention">Code</a></span></span></li>
<li><span class="news-date">2026.10</span><span class="news-text">🚀 I launched <a href="https://xubin04.github.io/efficient-ai-arxiv-daily/">Efficient AI · arXiv Daily</a>, a daily arXiv feed on efficient LLMs and visual generation.</span></li>
<li><span class="news-date">2026.09</span><span class="news-text">🎉 My first-author paper, <a href="https://neurips.cc/virtual/2026/poster/154661">IMTS-Tokenizer</a>, was accepted to <strong>NeurIPS 2026</strong>.</span></li>
<li><span class="news-date">2026.09</span><span class="news-text">🎓 I started the <strong>MAIR program at CUHK-Shenzhen</strong>.</span></li>
<li><span class="news-date">2026.08</span><span class="news-text">🚀 Our paper introducing <a href="https://arxiv.org/abs/2608.14391">RA-Bench</a>, a benchmark for detecting AI-generated videos in real-world crisis settings, is available on arXiv. <span class="news-links"><a href="https://github.com/Shuo-Liang-0111/RA-Bench">Code</a> · <a href="https://huggingface.co/datasets/liangshuo0111/RA-Bench">Dataset</a></span></span></li>
<li><span class="news-date">2026.07</span><span class="news-text">🚀 I joined <strong><a class="news-company-link" href="https://cardinal-agi.com/"><img class="news-company-logo" src="/images/infrec-logo.png" alt="" width="128" height="111">InfRec</a></strong>, a startup, as a <strong>Research Intern</strong>.</span></li>
<li><span class="news-date">2026.06</span><span class="news-text">🎓 I graduated from <strong><a href="https://www.sdu.edu.cn/">Shandong University</a></strong> with a B.S. in Artificial Intelligence.</span></li>
</ul>
</div>

# Publications
{: #publications .section-title .section-title-publication}

<h3 class="pub-subhead">Selected First-Author Publications</h3>

<div class="publication-list publication-list--selected">
  <div class="pub-item">
    <a class="pub-thumb pub-thumb--panoramic" href="/images/publications/ab-attention-overview.png" target="_blank" rel="noopener" aria-label="View the AB-Attention method overview at full size">
      <img src="/images/publications/ab-attention-overview.webp" alt="AB-Attention overview: query clustering for block scoring, probability-weighted sparse sampling, and fine-grained KV blocks packed into Tensor Core tiles." width="2400" height="565" decoding="async">
    </a>
    <div class="pub-body">
      <div class="pub-title"><a href="https://arxiv.org/abs/2610.39663">AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers</a></div>
      <div class="pub-authors"><strong>Bin Xu</strong>, Mo Zhang, Zhengfeiyang Zhang, Xinfeng Yang, Yixing Ma, Wei Wang, HeXin Wang, Pengfei Zhou, Wangbo Zhao.</div>
      <div class="pub-venue"><em>arXiv preprint</em>, arXiv:2610.39663, 2026. <span class="pub-links"><a href="https://arxiv.org/abs/2610.39663" aria-label="AB-Attention on arXiv">arXiv</a><a href="https://arxiv.org/pdf/2610.39663" aria-label="AB-Attention paper PDF">PDF</a><a href="https://infrec-cardinal.github.io/AB-Attention/" aria-label="AB-Attention project page">Project</a><a href="https://github.com/InfRec-Cardinal/AB-Attention" aria-label="AB-Attention source code">Code</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <a class="pub-thumb" href="/images/publications/imts-tokenizer-framework.png" target="_blank" rel="noopener" aria-label="View the IMTS-Tokenizer architecture at full size">
      <img src="/images/publications/imts-tokenizer-framework.webp" alt="IMTS-Tokenizer architecture: irregular observations are encoded with multi-scale IRAM and anchor-based tokenization, then processed by attention and a query-conditioned prediction head." width="1732" height="680" decoding="async">
    </a>
    <div class="pub-body">
      <div class="pub-title"><a href="https://neurips.cc/virtual/2026/poster/154661">IMTS-Tokenizer: Time-Aware Tokenization for Irregular Multivariate Time Series Forecasting</a></div>
      <div class="pub-authors"><strong>Bin Xu</strong>, Yinghua Li, Linqi Han, Xiaoyu Li, Xinghao Yang, Wei Liu, Yongshun Gong.</div>
      <div class="pub-venue"><em>Conference on Neural Information Processing Systems</em> (<strong>NeurIPS</strong>), 2026, Poster. <span class="pub-links"><a href="https://openreview.net/forum?id=ByB7qk2CMI" aria-label="IMTS-Tokenizer on OpenReview">OpenReview</a><a href="https://neurips.cc/virtual/2026/poster/154661" aria-label="IMTS-Tokenizer NeurIPS conference page">Conference</a></span></div>
    </div>
  </div>
</div>

<h3 class="pub-subhead">Selected Collaborative Publications <a href="https://scholar.google.com/citations?user=UDiUIGwAAAAJ&amp;hl=en">(Google Scholar)</a></h3>

<div class="publication-list">
  <div class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="https://www.ijcai.org/proceedings/2025/394">CAN-ST: Clustering Adaptive Normalization for Spatio-temporal OOD Learning</a></div>
      <div class="pub-authors">Min Yang, Yang An, Jinliang Deng, Xiaoyu Li, <strong>Bin Xu</strong>, Ji Zhong, Xiankai Lu, Yongshun Gong.</div>
      <div class="pub-venue"><em>International Joint Conference on Artificial Intelligence</em> (<strong>IJCAI</strong>), 2025. <span class="pub-links"><a href="https://www.ijcai.org/proceedings/2025/0394.pdf" aria-label="CAN-ST paper PDF">PDF</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="https://doi.org/10.1109/TKDE.2025.3565504">STDA: Spatio-Temporal Deviation Alignment Learning for Cross-City Fine-Grained Urban Flow Inference</a></div>
      <div class="pub-authors">Min Yang, Xiaoyu Li, <strong>Bin Xu</strong>, Xiushan Nie, Muming Zhao, Chengqi Zhang, Yu Zheng, Yongshun Gong.</div>
      <div class="pub-venue"><em>IEEE Transactions on Knowledge and Data Engineering</em> (<strong>TKDE</strong>), 2025. <span class="pub-links"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=10980031" aria-label="STDA paper PDF on IEEE Xplore" title="Institutional or subscription access may be required">PDF (IEEE)</a></span></div>
    </div>
  </div>
</div>

<h3 class="pub-subhead">Preprints</h3>

<div class="publication-list">
  <div class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="https://arxiv.org/abs/2611.38800">AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?</a></div>
      <div class="pub-authors">Pengfei Zhou, Yixing Ma, Weidong Tang, …, <strong>Bin Xu</strong>, …, Yang You.</div>
      <div class="pub-venue"><em>arXiv preprint</em>, arXiv:2611.38800, 2026. <span class="pub-links"><a href="https://arxiv.org/abs/2611.38800" aria-label="AAAWorld on arXiv">arXiv</a><a href="https://arxiv.org/pdf/2611.38800" aria-label="AAAWorld paper PDF">PDF</a><a href="https://bench.cardinal-agi.com/aaaworld" aria-label="AAAWorld project page">Project</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="https://arxiv.org/abs/2608.14391">Can We Defend Against AI-Generated Video Attacks on Real-World Crisis Events? A Systematic Evaluation of Detectors, Generators and Social Dissemination (RA-Bench)</a></div>
      <div class="pub-authors">Shuo Liang, Yixing Ma, Pengfei Zhou, …, <strong>Bin Xu</strong>, …, Wangbo Zhao.</div>
      <div class="pub-venue"><em>arXiv preprint</em>, arXiv:2608.14391, 2026. <span class="pub-links"><a href="https://arxiv.org/abs/2608.14391" aria-label="RA-Bench on arXiv">arXiv</a><a href="https://arxiv.org/pdf/2608.14391" aria-label="RA-Bench paper PDF">PDF</a><a href="https://ra-bench-crisis-video.yxgma811120.chatgpt.site/" aria-label="RA-Bench project page">Project</a><a href="https://github.com/Shuo-Liang-0111/RA-Bench" aria-label="RA-Bench source code">Code</a><a href="https://huggingface.co/datasets/liangshuo0111/RA-Bench" aria-label="RA-Bench dataset">Dataset</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <div class="pub-title"><a href="https://arxiv.org/abs/2508.04517">Channel-Independent Federated Traffic Prediction</a></div>
      <div class="pub-authors">Mo Zhang, Xiaoyu Li, <strong>Bin Xu</strong>, Meng Chen, Yongshun Gong.</div>
      <div class="pub-venue"><em>arXiv preprint</em>, arXiv:2508.04517, 2025. <span class="pub-links"><a href="https://arxiv.org/pdf/2508.04517" aria-label="Channel-Independent Federated Traffic Prediction paper PDF">PDF</a></span></div>
    </div>
  </div>
</div>

# Education
{: #education .section-title .section-title-education}

<div class="education-item">
  <div class="logo-container">
    <img src="/images/cuhksz-logo.webp" alt="CUHK-Shenzhen logo" width="200" height="200">
  </div>
  <div class="content">
    <div class="item-header">
      <div class="title">The Chinese University of Hong Kong, Shenzhen</div>
      <div class="date">2026.09 – Present</div>
    </div>
    <div class="subtitle">MAIR program</div>
    <div class="description">Under the guidance of <a href="https://wangbo-zhao.github.io/">Wangbo Zhao</a> and <a href="https://lancezpf.github.io/">Pengfei Zhou</a></div>
  </div>
</div>

<div class="education-item">
  <div class="logo-container logo-container-sdu"><img src="/images/sdu-logo.svg" alt="Shandong University logo" width="525" height="163"></div>
  <div class="content">
    <div class="item-header">
      <div class="title">Shandong University</div>
      <div class="date">2022.09 – 2026.06</div>
    </div>
    <div class="subtitle">B.S. in Artificial Intelligence, School of Software</div>
  </div>
</div>

<div id="research-experience"></div>

# Internships
{: #internships .section-title .section-title-internship}

<div class="internship-item">
  <div class="logo-container"><img src="/images/infrec-logo.png" alt="InfRec logo" width="128" height="111"></div>
  <div class="content">
    <div class="item-header">
      <div class="title"><a href="https://cardinal-agi.com/">InfRec</a></div>
      <div class="date">2026.07 – Present</div>
    </div>
    <div class="subtitle">Research Intern · Startup</div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container" aria-hidden="true"><span class="logo-placeholder">AI</span></div>
  <div class="content">
    <div class="item-header">
      <div class="title">Efficient AI</div>
      <div class="date">2026.03 – Present</div>
    </div>
    <div class="description">Research under the guidance of <a href="https://wangbo-zhao.github.io/">Wangbo Zhao</a></div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container"><img src="/images/ucf-logo.png" alt="University of Central Florida logo" width="192" height="192"></div>
  <div class="content">
    <div class="item-header">
      <div class="title"><a href="https://excel-lab.github.io/EXcel-Lab-Website/">EXCEL Lab</a></div>
      <div class="date">2025.10 – 2025.12</div>
    </div>
    <div class="subtitle">University of Central Florida</div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container">
    <img src="/images/hkust-gz-logo.webp" alt="HKUST (Guangzhou) logo" width="400" height="112">
  </div>
  <div class="content">
    <div class="item-header">
      <div class="title">DI<sup>2</sup> Lab</div>
      <div class="date">2025.06 – 2025.09</div>
    </div>
    <div class="subtitle">The Hong Kong University of Science and Technology (Guangzhou)</div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container logo-container-sdu"><img src="/images/sdu-logo.svg" alt="Shandong University logo" width="525" height="163"></div>
  <div class="content">
    <div class="item-header">
      <div class="title"><a href="https://time.sdu.edu.cn/index.htm">Time Lab</a></div>
      <div class="date">2023.05 – 2025.05</div>
    </div>
    <div class="subtitle">Shandong University</div>
    <div class="description">Research under the guidance of <a href="https://faculty.sdu.edu.cn/gongyongshun/zh_CN/index.htm">Yongshun Gong</a></div>
  </div>
</div>
