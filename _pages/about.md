---
layout: home
stylesheet: /assets/css/home.css
permalink: /
title: ""
excerpt: "Master's student in the MAIR program at CUHK-Shenzhen, researching efficient AI."
updated: 2027-01-01
redirect_from:
  - /about/
  - /about.html
---

{% assign author = site.author %}
<section id="about-me" aria-labelledby="name">
  <div class="identity">
    <h1 id="name">{{ author.name }}</h1>
    <p>{{ author.location }}</p>
  </div>
  <figure>
    <img src="{{ author.avatar | relative_url }}" alt="{{ author.name }}" width="350" height="545" fetchpriority="high">
    <figcaption>High attention, low ego, real impact.</figcaption>
  </figure>
  <div class="bio">
    <p>I’m a master’s student in the MAIR program at <a href="https://www.cuhk.edu.cn/en" title="The Chinese University of Hong Kong, Shenzhen"><strong>CUHK-Shenzhen</strong></a>, advised by <a href="https://wangbo-zhao.github.io/"><strong>Wangbo Zhao</strong></a> and <a href="https://lancezpf.vercel.app/"><strong>Pengfei Zhou</strong></a>. Previously, I earned my B.S. in Artificial Intelligence from <a href="https://www.sdu.edu.cn/">Shandong University</a> in June 2026.</p>
    <p>My research focuses on <strong>efficient model architectures and training algorithms</strong>. I am interested in rethinking how foundation models are structured and optimized so that they learn more effectively, scale more smoothly, and deliver stronger capabilities under finite compute budgets.</p>
    <p class="seeking-note">I am actively seeking research internship opportunities in <strong>LLMs and efficient AI</strong> (e.g., efficient attention, efficient pre-training, and efficient post-training). Feel free to reach out via <a class="email-link" href="mailto:{{ author.email }}" data-email="{{ author.email }}" title="{{ author.email }}">email</a> or <a class="image-popup" href="{{ author.wechat_qr | relative_url }}" aria-label="WeChat QR code">WeChat</a>!</p>
  </div>
  <nav class="contacts" aria-label="Contact and profiles">
    <a class="email-link" href="mailto:{{ author.email }}" data-email="{{ author.email }}" title="{{ author.email }}"><i class="fas fa-envelope" aria-hidden="true"></i>Email</a>
    <a href="{{ author.googlescholar | escape }}"><i class="fas fa-graduation-cap" aria-hidden="true"></i>Google Scholar</a>
    <a href="https://github.com/{{ author.github }}"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
    <a href="{{ author.openreview }}"><i class="fas fa-book-open" aria-hidden="true"></i>OpenReview</a>
    <a class="image-popup" href="{{ author.wechat_qr | relative_url }}" aria-label="WeChat QR code"><i class="fab fa-weixin" aria-hidden="true"></i>WeChat</a>
    <a href="{{ author.xiaohongshu }}"><i class="fas fa-book" aria-hidden="true"></i>RedNote</a>
  </nav>
</section>

<section id="news" aria-labelledby="news-heading">
  <h2 id="news-heading">News</h2>
  <ul class="news-list">
    <li><span class="news-date">2026.12</span><span class="news-text">🎉 Two papers, <a href="https://arxiv.org/abs/2608.08802">Improving Generalization Robustness of Multimodal RLVR</a> and <a href="https://arxiv.org/abs/2608.14391">RA-Bench</a>, were accepted to <strong>ICLR 2027</strong>.</span></li>
    <li><span class="news-date">2026.12</span><span class="news-text">🚀 Our paper introducing <a href="https://arxiv.org/abs/2612.01719">DyWAM</a>, a dynamic computation framework for World Action Models in efficient robotic manipulation, is available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2612.01719">PDF</a></span></span></li>
    <li><span class="news-date">2026.11</span><span class="news-text">🚀 Our paper introducing <a href="https://arxiv.org/abs/2611.38800">AAAWorld</a>, a benchmark that uses human gameplay evaluations to assess AI-generated games, is available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2611.38800">PDF</a> · <a href="https://bench.cardinal-agi.com/aaaworld">Project</a></span></span></li>
    <li><span class="news-date">2026.10</span><span class="news-text">🚀 My first-author paper, <a href="https://arxiv.org/abs/2610.39663">AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers</a>, is now available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2610.39663">PDF</a> · <a href="https://infrec-cardinal.github.io/AB-Attention/">Project</a> · <a href="https://github.com/InfRec-Cardinal/AB-Attention">Code</a></span></span></li>
    <li><span class="news-date">2026.10</span><span class="news-text">🚀 I launched <a href="https://xubin04.github.io/efficient-ai-arxiv-daily/">Efficient AI · arXiv Daily</a>, a daily arXiv feed on efficient LLMs and visual generation.</span></li>
  </ul>
  <details>
    <summary><span>Earlier news</span><span>Show less</span></summary>
    <ul class="news-list">
      <li><span class="news-date">2026.09</span><span class="news-text">🎉 My first-author paper, <a href="https://neurips.cc/virtual/2026/poster/154661">IMTS-Tokenizer</a>, was accepted to <strong>NeurIPS 2026</strong>.</span></li>
      <li><span class="news-date">2026.09</span><span class="news-text">🎓 I started the <strong>MAIR program at CUHK-Shenzhen</strong>.</span></li>
      <li><span class="news-date">2026.08</span><span class="news-text">🚀 Our paper introducing <a href="https://arxiv.org/abs/2608.14391">RA-Bench</a>, a benchmark for detecting AI-generated videos in real-world crisis settings, is available on arXiv. <span class="news-links"><a href="https://github.com/Shuo-Liang-0111/RA-Bench">Code</a> · <a href="https://huggingface.co/datasets/liangshuo0111/RA-Bench">Dataset</a></span></span></li>
      <li><span class="news-date">2026.08</span><span class="news-text">🚀 Our paper <a href="https://arxiv.org/abs/2608.08802">Improving Generalization Robustness of Multimodal RLVR</a> is available on arXiv. <span class="news-links"><a href="https://arxiv.org/pdf/2608.08802">PDF</a></span></span></li>
      <li><span class="news-date">2026.07</span><span class="news-text">🚀 I joined <strong><a class="news-company-link" href="https://cardinal-agi.com/"><img class="news-company-logo" src="/images/infrec-logo.png" alt="" width="128" height="111">InfRec</a></strong>, a startup, as a <strong>Research Intern</strong>.</span></li>
      <li><span class="news-date">2026.06</span><span class="news-text">🎓 I graduated from <strong><a href="https://www.sdu.edu.cn/">Shandong University</a></strong> with a B.S. in Artificial Intelligence.</span></li>
    </ul>
  </details>
</section>

<div class="section-heading" id="publications">
  <h2>Publications</h2>
</div>

<h3 class="pub-subhead">Selected First-Author Publications <a href="https://scholar.google.com/citations?user=UDiUIGwAAAAJ&amp;hl=en">(full list)</a></h3>

<div class="publication-list publication-list--featured">
  <div class="pub-item">
    <div class="pub-thumb">
      <a href="/images/publications/ab-attention-overview.png" target="_blank" rel="noopener" aria-label="View the AB-Attention method overview at full size">
        <img src="/images/publications/ab-attention-overview.webp" alt="AB-Attention overview: intra-block clustering selector, probability-weighted sparse sampling, and fine-grained tiled execution." width="2400" height="565" decoding="async">
      </a>
    </div>
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2610.39663">AB-Attention: Accurate Block Attention for Accelerating Video Diffusion Transformers</a></h4>
      <div class="pub-authors"><strong>Bin Xu</strong>, Mo Zhang, Zhengfeiyang Zhang, Xinfeng Yang, Yixing Ma, Wei Wang, HeXin Wang, Pengfei Zhou, Wangbo Zhao.</div>
      <div class="pub-venue"><span><em>arXiv preprint</em>, arXiv:2610.39663, 2026.</span> <span class="resources"> <a href="https://arxiv.org/abs/2610.39663" aria-label="AB-Attention on arXiv">arXiv</a> &middot; <a href="https://arxiv.org/pdf/2610.39663" aria-label="AB-Attention paper PDF">PDF</a> &middot; <a href="https://infrec-cardinal.github.io/AB-Attention/" aria-label="AB-Attention project page">Project</a> &middot; <a href="https://github.com/InfRec-Cardinal/AB-Attention" aria-label="AB-Attention source code">Code</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-thumb">
      <a href="/images/publications/imts-tokenizer-framework.png" target="_blank" rel="noopener" aria-label="View the IMTS-Tokenizer architecture at full size">
        <img src="/images/publications/imts-tokenizer-framework.webp" alt="IMTS-Tokenizer architecture: multi-scale IRAM, anchor-based tokenization, multi-head attention, and query-conditioned prediction head." width="1732" height="680" decoding="async">
      </a>
    </div>
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://neurips.cc/virtual/2026/poster/154661">IMTS-Tokenizer: Time-Aware Tokenization for Irregular Multivariate Time Series Forecasting</a></h4>
      <div class="pub-authors"><strong>Bin Xu</strong>, Yinghua Li, Linqi Han, Xiaoyu Li, Xinghao Yang, Wei Liu, Yongshun Gong.</div>
      <div class="pub-venue"><span><em>Conference on Neural Information Processing Systems</em> (<strong>NeurIPS</strong>), 2026, Poster.</span> <span class="resources"> <a href="https://openreview.net/forum?id=ByB7qk2CMI" aria-label="IMTS-Tokenizer on OpenReview">OpenReview</a> &middot; <a href="https://neurips.cc/virtual/2026/poster/154661" aria-label="IMTS-Tokenizer NeurIPS conference page">Conference</a></span></div>
    </div>
  </div>
</div>

<h3 class="pub-subhead">Selected Collaborative Publications <a href="https://scholar.google.com/citations?user=UDiUIGwAAAAJ&amp;hl=en">(full list)</a></h3>

<div class="publication-list">
  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2608.08802">Improving Generalization Robustness of Multimodal RLVR</a></h4>
      <div class="pub-authors">Pengfei Zhou, Zhiwei Tang, Chenrui Zhou, Lama Moukheiber, Yixing Ma, <strong>Bin Xu</strong>, Jiajun Song, Zhenglin Wan, Wangbo Zhao, Jiasheng Tang, Bohan Zhuang, Fan Wang, Yang You.</div>
      <div class="pub-venue"><span><em>International Conference on Learning Representations</em> (<strong>ICLR</strong>), 2027.</span> <span class="resources"> <a href="https://arxiv.org/abs/2608.08802" aria-label="Improving Generalization Robustness of Multimodal RLVR on arXiv">arXiv</a> &middot; <a href="https://arxiv.org/pdf/2608.08802" aria-label="Improving Generalization Robustness of Multimodal RLVR paper PDF">PDF</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2608.14391">Can We Defend Against AI-Generated Video Attacks on Real-World Crisis Events? A Systematic Evaluation of Detectors, Generators and Social Dissemination (RA-Bench)</a></h4>
      <div class="pub-authors">Shuo Liang, Yixing Ma, Pengfei Zhou, …, <strong>Bin Xu</strong>, …, Wangbo Zhao.</div>
      <div class="pub-venue"><span><em>International Conference on Learning Representations</em> (<strong>ICLR</strong>), 2027.</span> <span class="resources"> <a href="https://arxiv.org/abs/2608.14391" aria-label="RA-Bench on arXiv">arXiv</a> &middot; <a href="https://arxiv.org/pdf/2608.14391" aria-label="RA-Bench paper PDF">PDF</a> &middot; <a href="https://ra-bench-crisis-video.yxgma811120.chatgpt.site/" aria-label="RA-Bench project page">Project</a> &middot; <a href="https://github.com/Shuo-Liang-0111/RA-Bench" aria-label="RA-Bench source code">Code</a> &middot; <a href="https://huggingface.co/datasets/liangshuo0111/RA-Bench" aria-label="RA-Bench dataset">Dataset</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://www.ijcai.org/proceedings/2025/394">CAN-ST: Clustering Adaptive Normalization for Spatio-temporal OOD Learning</a></h4>
      <div class="pub-authors">Min Yang, Yang An, Jinliang Deng, Xiaoyu Li, <strong>Bin Xu</strong>, Ji Zhong, Xiankai Lu, Yongshun Gong.</div>
      <div class="pub-venue"><span><em>International Joint Conference on Artificial Intelligence</em> (<strong>IJCAI</strong>), 2025.</span> <span class="resources"> <a href="https://www.ijcai.org/proceedings/2025/0394.pdf" aria-label="CAN-ST paper PDF">PDF</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://doi.org/10.1109/TKDE.2025.3565504">STDA: Spatio-Temporal Deviation Alignment Learning for Cross-City Fine-Grained Urban Flow Inference</a></h4>
      <div class="pub-authors">Min Yang, Xiaoyu Li, <strong>Bin Xu</strong>, Xiushan Nie, Muming Zhao, Chengqi Zhang, Yu Zheng, Yongshun Gong.</div>
      <div class="pub-venue"><span><em>IEEE Transactions on Knowledge and Data Engineering</em> (<strong>TKDE</strong>), 2025.</span> <span class="resources"> <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=10980031" aria-label="STDA paper PDF on IEEE Xplore" title="Institutional or subscription access may be required">PDF (IEEE)</a></span></div>
    </div>
  </div>
</div>

<h3 class="pub-subhead">Preprints</h3>

<div class="publication-list">
  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2612.01719">DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation</a></h4>
      <div class="pub-authors">Haotian Zheng, Evan Zhang, Haoyuan Chen, Yue Su, Weidong Tang, <strong>Bin Xu</strong>, Pengfei Zhou, Zhenglin Wan, Wei Wang, Wangbo Zhao.</div>
      <div class="pub-venue"><span><em>arXiv preprint</em>, arXiv:2612.01719, 2026.</span> <span class="resources"> <a href="https://arxiv.org/abs/2612.01719" aria-label="DyWAM on arXiv">arXiv</a> &middot; <a href="https://arxiv.org/pdf/2612.01719" aria-label="DyWAM paper PDF">PDF</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2611.38800">AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?</a></h4>
      <div class="pub-authors">Pengfei Zhou, Yixing Ma, Weidong Tang, …, <strong>Bin Xu</strong>, …, Yang You.</div>
      <div class="pub-venue"><span><em>arXiv preprint</em>, arXiv:2611.38800, 2026.</span> <span class="resources"> <a href="https://arxiv.org/abs/2611.38800" aria-label="AAAWorld on arXiv">arXiv</a> &middot; <a href="https://arxiv.org/pdf/2611.38800" aria-label="AAAWorld paper PDF">PDF</a> &middot; <a href="https://bench.cardinal-agi.com/aaaworld" aria-label="AAAWorld project page">Project</a></span></div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-body">
      <h4 class="pub-title"><a href="https://arxiv.org/abs/2508.04517">Channel-Independent Federated Traffic Prediction</a></h4>
      <div class="pub-authors">Mo Zhang, Xiaoyu Li, <strong>Bin Xu</strong>, Meng Chen, Yongshun Gong.</div>
      <div class="pub-venue"><span><em>arXiv preprint</em>, arXiv:2508.04517, 2025.</span> <span class="resources"> <a href="https://arxiv.org/pdf/2508.04517" aria-label="Channel-Independent Federated Traffic Prediction paper PDF">PDF</a></span></div>
    </div>
  </div>
</div>

<h2 id="education">Education</h2>

<div class="cv-row cv-row--edu">
<div class="education-item">
  <div class="logo-container">
    <img src="/images/cuhksz-logo.webp" alt="CUHK-Shenzhen logo" width="200" height="200">
  </div>
  <div class="content">
    <div class="title">The Chinese University of Hong Kong, Shenzhen</div>
    <div class="subtitle">MAIR program</div>
    <div class="date">2026.09 – Present</div>
    <div class="description">Under the guidance of <a href="https://wangbo-zhao.github.io/">Wangbo Zhao</a> and <a href="https://lancezpf.vercel.app/">Pengfei Zhou</a></div>
  </div>
</div>

<div class="education-item">
  <div class="logo-container logo-container-sdu"><img src="/images/sdu-logo.svg" alt="Shandong University logo" width="525" height="163"></div>
  <div class="content">
    <div class="title">Shandong University</div>
    <div class="subtitle">B.S. in Artificial Intelligence, School of Software</div>
    <div class="date">2022.09 – 2026.06</div>
  </div>
</div>
</div>

<div id="research-experience"></div>

<h2 id="internships">Internships</h2>

<div class="cv-row cv-row--intern">
<div class="internship-item">
  <div class="logo-container"><img src="/images/infrec-logo.png" alt="InfRec logo" width="128" height="111"></div>
  <div class="content">
    <div class="title"><a href="https://cardinal-agi.com/">InfRec</a></div>
    <div class="subtitle">Research Intern · Startup</div>
    <div class="date">2026.07 – Present</div>
    <div class="description">Mentored by <a href="https://lancezpf.vercel.app/">Pengfei Zhou</a></div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container" aria-hidden="true"><span class="logo-placeholder">AI</span></div>
  <div class="content">
    <div class="title">Efficient AI</div>
    <div class="date">2026.03 – Present</div>
    <div class="description">Research under the guidance of <a href="https://wangbo-zhao.github.io/">Wangbo Zhao</a></div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container"><img src="/images/ucf-logo.png" alt="University of Central Florida logo" width="192" height="192"></div>
  <div class="content">
    <div class="title"><a href="https://excel-lab.github.io/EXcel-Lab-Website/">EXCEL Lab</a></div>
    <div class="subtitle">University of Central Florida</div>
    <div class="date">2025.10 – 2025.12</div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container">
    <img src="/images/hkust-gz-logo.webp" alt="HKUST (Guangzhou) logo" width="400" height="112">
  </div>
  <div class="content">
    <div class="title">DI<sup>2</sup> Lab</div>
    <div class="subtitle">The Hong Kong University of Science and Technology (Guangzhou)</div>
    <div class="date">2025.06 – 2025.09</div>
  </div>
</div>

<div class="internship-item">
  <div class="logo-container logo-container-sdu"><img src="/images/sdu-logo.svg" alt="Shandong University logo" width="525" height="163"></div>
  <div class="content">
    <div class="title"><a href="https://time.sdu.edu.cn/index.htm">Time Lab</a></div>
    <div class="subtitle">Shandong University</div>
    <div class="date">2023.05 – 2025.05</div>
    <div class="description">Research under the guidance of <a href="https://faculty.sdu.edu.cn/gongyongshun/zh_CN/index.htm">Yongshun Gong</a></div>
  </div>
</div>
</div>
