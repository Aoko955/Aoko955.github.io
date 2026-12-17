---
permalink: /
layout: jon
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

<p>I am a Ph.D. student in Electronic and Computer Engineering at the Hong Kong University of Science and Technology (HKUST), advised by Prof. <a href="https://eejzhang.people.ust.hk/home.html">Jun Zhang</a>. I received my B.Eng. in Information Science and Technology from Harbin Institute of Technology, Shenzhen.</p>

<p>My research focuses on building <strong>efficient and high-performing multimodal generative models</strong>. Currently, I explore scalable and high-fidelity pre-training architecture design for video generation foundation models, including pixel-space diffusion. My prior work spans long-horizon, real-time streaming joint audio-video generation, video VAE decoder acceleration, interactive world model and so on.</p>

<p>I am always happy to chat about research and potential collaborations — feel free to <a href="mailto:lzhubb@connect.ust.hk">reach out</a>.</p>

<p>Aside from work and studying, I am a sports lover, including, but not limited to, badminton 🏸, running 🏃, and cycling 🚴.</p>

<span class='anchor' id='-news'></span>
# News

<div class="news-box" markdown="1">
- *2026.12*: &nbsp;🎉 Our papers <strong>Radian</strong> and <strong>RIGen</strong> are accepted by <strong>ICLR 2027</strong>! Congrats to Fangyu and Mengfei!
- *2026.12*: &nbsp;Our paper <strong>Beyond-the-Window</strong> is released.
- *2026.12*: &nbsp;Our paper <strong>StripeAttn</strong> is released.
- *2026.12*: &nbsp;Our paper <strong>GeoBayes-CR</strong> is released.
- *2026.10*: &nbsp;Join <strong>ByteDance</strong> as a research intern.
- *2026.10*: &nbsp;Our paper <strong>RIGen</strong> is released.
- *2026.09*: &nbsp;Our papers <strong>Salt++</strong> and <strong>Radian</strong> are released.
- *2026.08*: &nbsp;Our paper <strong>Omni-LiveAvatar</strong> is released.
- *2026.05*: &nbsp;🎉 Our <strong>Flash-VAED</strong> is accepted by <strong>ICML 2026</strong>.
- *2026.04*: &nbsp;Join <strong>Vivix AI</strong> as research intern.
- *2026.03*: &nbsp;Our papers <strong>VLMQ</strong> and <strong>PrismMirror</strong> are released.
- *2026.02*: &nbsp;Our paper <strong>Flash-VAED</strong> is released.
- *2025.09*: &nbsp;Join <strong>iComAI Lab</strong> as Ph.D. student.
</div>

<span class='anchor' id='-publications'></span>
# Publications | <a class="pub-full-list" href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">Full List</a>

<table class="pub-table" id="tbPublications">
<tbody>

<tr class="pub-cat"><td colspan="2"><b>/*Conference*/</b></td></tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/flash_vaed.png?v={{ site.time | date: '%s' }}" width="285" alt="Flash-VAED" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Flash-VAED: Plug-and-Play VAE Decoders for Efficient Video Generation</b></p>
    <p class="pub-authors"><b>Lunjie Zhu</b>, <a href="https://harahan.github.io/" target="_blank" rel="noopener">Yushi Huang</a>, <a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <a href="https://yufeixue.tech/" target="_blank" rel="noopener">Yufei Xue</a>, <a href="https://www.liuzhening.top/" target="_blank" rel="noopener">Zhening Liu</a>, <a href="https://scholar.google.com/citations?user=ueArr5YAAAAJ&amp;hl=en" target="_blank" rel="noopener">Yumeng Zhang</a>, <a href="https://zhlinup.github.io/" target="_blank" rel="noopener">Zehong Lin</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-venue"><em>International Conference on Machine Learning (<b>ICML</b>), 2026</em></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2602.19161" target="_blank" rel="noopener">paper</a>]
      [<a href="https://github.com/Aoko955/Flash-VAED" target="_blank" rel="noopener">code</a>]
      [<a href="https://huggingface.co/Aoko955/Flash-VAED" target="_blank" rel="noopener">models</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/Aoko955/Flash-VAED"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Aoko955/Flash-VAED?style=social"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_rad.png?v={{ site.time | date: '%s' }}" width="285" alt="RAD" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Enhancing Autoregressive Video Generation via Representation Adversarial Distillation</b></p>
    <p class="pub-authors"><a href="https://github.com/rslinfy" target="_blank" rel="noopener">Fangyu Lin</a>, <a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <b>Lunjie Zhu</b>, <a href="https://zhangyi-3.github.io/" target="_blank" rel="noopener">Yi Zhang</a>, <a href="https://www.liuzhening.top/" target="_blank" rel="noopener">Zhening Liu</a>, <a href="https://tianhang-wang.github.io/" target="_blank" rel="noopener">Tianhang Wang</a>, <a href="https://murphylmf.github.io/" target="_blank" rel="noopener">Mengfei Li</a>, <a href="https://scholar.google.com/citations?user=ueArr5YAAAAJ&amp;hl=en" target="_blank" rel="noopener">Yumeng Zhang</a>, <a href="https://scholar.google.com/citations?user=Bd3v08QAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Guanglu Song</a>, <a href="https://scholar.google.com/citations?user=Lzb6A1sAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Yu Liu</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-venue"><em>International Conference on Learning Representations (<b>ICLR</b>), 2027</em></p>
    <p class="pub-links-line">[<a href="https://arxiv.org/abs/2609.40037" target="_blank" rel="noopener">paper</a>]</p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_rigen.jpg?v={{ site.time | date: '%s' }}" width="285" alt="RIGen overview" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>RIGen: Beyond Action Following with Reciprocal Interaction in Generative Gameplay</b></p>
    <p class="pub-authors"><a href="https://murphylmf.github.io/" target="_blank" rel="noopener">Mengfei Li</a>, <a href="https://zhangyi-3.github.io/" target="_blank" rel="noopener">Yi Zhang</a>, <a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <b>Lunjie Zhu</b>, <a href="https://github.com/rslinfy" target="_blank" rel="noopener">Fangyu Lin</a>, <a href="https://scholar.google.com/citations?hl=zh-CN&amp;user=8eTLCkwAAAAJ&amp;view_op=list_works&amp;sortby=pubdate" target="_blank" rel="noopener">Peng Li</a>, <a href="https://scholar.google.com/citations?user=Bd3v08QAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Guanglu Song</a>, <a href="https://scholar.google.com/citations?user=Lzb6A1sAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Yu Liu</a>, <a href="https://scholar.google.com/citations?user=77lSoywAAAAJ&amp;hl=en" target="_blank" rel="noopener">Wei Xue</a>, <a href="https://scholar.google.com/citations?user=g20Q12MAAAAJ&amp;hl=en" target="_blank" rel="noopener">Wenhan Luo</a>, <a href="https://scholar.google.com/citations?user=-0q6cIYAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Yike Guo</a></p>
    <p class="pub-venue"><em>International Conference on Learning Representations (<b>ICLR</b>), 2027</em></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2610.20811" target="_blank" rel="noopener">paper</a>]
      [<a href="https://murphylmf.github.io/RIGen/" target="_blank" rel="noopener">project</a>]
      [<a href="https://github.com/murphylmf/RIGen" target="_blank" rel="noopener">code</a>]
      [<a href="https://huggingface.co/Murphyyyy/RIGen" target="_blank" rel="noopener">models</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/murphylmf/RIGen"><img alt="GitHub stars" src="https://img.shields.io/github/stars/murphylmf/RIGen?style=social"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-cat"><td colspan="2"><b>/*Preprints*/</b></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_omni_liveavatar.jpg?v={{ site.time | date: '%s' }}" width="285" alt="Omni-LiveAvatar" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Omni-LiveAvatar: Minute-Level Real-Time Streaming Joint Audio-Visual Avatar Generation</b></p>
    <p class="pub-authors"><b>Lunjie Zhu</b>, <a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <a href="https://github.com/rslinfy" target="_blank" rel="noopener">Fangyu Lin</a>, <a href="https://zhangyi-3.github.io/" target="_blank" rel="noopener">Yi Zhang</a>, <a href="https://www.liuzhening.top/" target="_blank" rel="noopener">Zhening Liu</a>, <a href="https://murphylmf.github.io/" target="_blank" rel="noopener">Mengfei Li</a>, <a href="https://scholar.google.com/citations?user=ueArr5YAAAAJ&amp;hl=en" target="_blank" rel="noopener">Yumeng Zhang</a>, <a href="https://scholar.google.com/citations?user=Bd3v08QAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Guanglu Song</a>, <a href="https://scholar.google.com/citations?user=Lzb6A1sAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Yu Liu</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2608.13602" target="_blank" rel="noopener">paper</a>]
      [<a href="https://github.com/Aoko955/Omni-LiveAvatar" target="_blank" rel="noopener">code</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/Aoko955/Omni-LiveAvatar"><img alt="GitHub stars" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FAoko955%2FOmni-LiveAvatar&amp;query=%24.stargazers_count&amp;style=social&amp;logo=github&amp;label=Stars"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_beyond_the_window.png?v={{ site.time | date: '%s' }}" width="285" alt="Beyond-the-Window state memory framework" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Beyond-the-Window: Learning State Memory for Long-Horizon Streaming and Interactive Video Generation</b></p>
    <p class="pub-authors"><a href="https://scholar.google.com/citations?user=ij_a-FMAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Hongze Chen</a><sup>*</sup>, <b>Lunjie Zhu</b><sup>*</sup>, <a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <a href="https://scholar.google.com/citations?user=o41-Nj8AAAAJ&amp;hl=zh-TW" target="_blank" rel="noopener">Runze Zhang</a>, <a href="https://scholar.google.com/citations?user=Ec6QLl0AAAAJ&amp;hl=en" target="_blank" rel="noopener">Weikai Chen</a>, <a href="https://scholar.google.com/citations?user=Xl1F6CAAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Keyang Luo</a>, <a href="https://openreview.net/profile?id=~Yingda_Yin1" target="_blank" rel="noopener">Yingda Yin</a>, <a href="https://scholar.google.com/citations?user=2Z1GJ50AAAAJ&amp;hl=en" target="_blank" rel="noopener">Xin Wang</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2612.25314" target="_blank" rel="noopener">paper</a>]
      [<a href="https://stopaimme.github.io/Beyond-the-Window/" target="_blank" rel="noopener">project</a>]
      [<a href="https://github.com/stopaimme/Beyond-the-Window" target="_blank" rel="noopener">code</a>]
      [<a href="https://huggingface.co/BackRabb1t/Beyond-the-Window" target="_blank" rel="noopener">models</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/stopaimme/Beyond-the-Window"><img alt="GitHub stars" src="https://img.shields.io/github/stars/stopaimme/Beyond-the-Window?style=social"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_stripeattn.svg?v={{ site.time | date: '%s' }}" width="285" alt="StripeAttn framework overview" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation</b></p>
    <p class="pub-authors"><a href="https://openreview.net/profile?id=%7EQirui_Chen3" target="_blank" rel="noopener">Qirui Chen</a><sup>*</sup>, <b>Lunjie Zhu</b><sup>*</sup>, <a href="https://scholar.google.com/citations?user=ueArr5YAAAAJ&amp;hl=en" target="_blank" rel="noopener">Yumeng Zhang</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2612.12344" target="_blank" rel="noopener">paper</a>]
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_saltpp.png?v={{ site.time | date: '%s' }}" width="285" alt="Salt++" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Salt++: Context-Aligned Post-Training for Few-Step Streaming Multimodal Generation</b></p>
    <p class="pub-authors"><a href="https://xingtongge.github.io/" target="_blank" rel="noopener">Xingtong Ge</a>, <a href="https://yutongwang1012.github.io/" target="_blank" rel="noopener">Yutong Wang</a>, <b>Lunjie Zhu</b>, <a href="https://edapinenut.github.io/" target="_blank" rel="noopener">Haitao Lin</a>, <a href="https://github.com/rslinfy" target="_blank" rel="noopener">Fangyu Lin</a>, <a href="https://harahan.github.io/" target="_blank" rel="noopener">Yushi Huang</a>, <a href="https://openreview.net/profile?id=~Xin_Zhang68" target="_blank" rel="noopener">Xin Zhang</a>, <a href="https://zhangyi-3.github.io/" target="_blank" rel="noopener">Yi Zhang</a>, <a href="https://scholar.google.com/citations?user=Lzb6A1sAAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Yu Liu</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2609.36995" target="_blank" rel="noopener">paper</a>]
      [<a href="https://github.com/XingtongGe/Saltpp" target="_blank" rel="noopener">code</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/XingtongGe/Saltpp"><img alt="GitHub stars" src="https://img.shields.io/github/stars/XingtongGe/Saltpp?style=social"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_prismmirror.png?v={{ site.time | date: '%s' }}" width="285" alt="PrismMirror" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Real-Time Human Frontal View Synthesis from a Single Image</b></p>
    <p class="pub-authors"><a href="https://github.com/rslinfy" target="_blank" rel="noopener">Fangyu Lin</a>*, <a href="https://zhenliuzju.github.io/huyingdong/" target="_blank" rel="noopener">Yingdong Hu</a>*, <b>Lunjie Zhu</b>, <a href="https://www.liuzhening.top/" target="_blank" rel="noopener">Zhening Liu</a>, <a href="https://harahan.github.io/" target="_blank" rel="noopener">Yushi Huang</a>, <a href="https://zhlinup.github.io/" target="_blank" rel="noopener">Zehong Lin</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2603.15433" target="_blank" rel="noopener">paper</a>]
      [<a href="https://github.com/rslinfy/PrismMirror" target="_blank" rel="noopener">code</a>]
      <a class="pub-stars" target="_blank" rel="noopener" href="https://github.com/rslinfy/PrismMirror"><img alt="GitHub stars" src="https://img.shields.io/github/stars/rslinfy/PrismMirror?style=social"></a>
    </p>
  </td>
</tr>
<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2025_vlmq.png?v={{ site.time | date: '%s' }}" width="285" alt="VLMQ" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>VLMQ: Efficient Post-Training Quantization for Large Vision-Language Models via Hessian Augmentation</b></p>
    <p class="pub-authors"><a href="https://yufeixue.tech/" target="_blank" rel="noopener">Yufei Xue</a>, <a href="https://harahan.github.io/" target="_blank" rel="noopener">Yushi Huang</a>, <b>Lunjie Zhu</b>, <a href="https://shaojiawei07.github.io/" target="_blank" rel="noopener">Jiawei Shao</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">[<a href="https://arxiv.org/abs/2508.03351" target="_blank" rel="noopener">paper</a>]</p>
  </td>
</tr>

<tr class="pub-spacer"><td colspan="2"></td></tr>

<tr class="pub-row">
  <td class="pub-thumb">
    <img src="images/indexpics/2026_geobayes_cr.png?v={{ site.time | date: '%s' }}" width="285" alt="GeoBayes-CR framework overview" loading="lazy" decoding="async">
  </td>
  <td class="pub-detail">
    <p class="pub-title-line"><b>Phases Shift, Geometry Persists: Learning Multipath Priors for High-Mobility Channel Recovery</b></p>
    <p class="pub-authors"><a href="https://scholar.google.com/citations?user=ueArr5YAAAAJ&amp;hl=en" target="_blank" rel="noopener">Yumeng Zhang</a>, <a href="https://scholar.google.com/citations?user=WN7-Mz4AAAAJ&amp;hl=zh-CN" target="_blank" rel="noopener">Jiajia Guo</a>, <a href="https://ieeexplore.ieee.org/author/37086588897" target="_blank" rel="noopener">Wangqian Chen</a>, <b>Lunjie Zhu</b>, <a href="https://scholar.google.com/citations?user=xGkd6qwAAAAJ&amp;hl=en" target="_blank" rel="noopener">Shi Jin</a>, <a href="https://eejzhang.people.ust.hk/" target="_blank" rel="noopener">Jun Zhang</a></p>
    <p class="pub-links-line">
      [<a href="https://arxiv.org/abs/2612.09693" target="_blank" rel="noopener">paper</a>]
    </p>
  </td>
</tr>

</tbody>
</table>

<span class='anchor' id='-educations'></span>
# Education

<div class="cv-list">

<div class="cv-item">
  <img class="cv-logo" src="images/logos/hkust.png" alt="HKUST">
  <div class="cv-info">
    <div class="cv-org">The Hong Kong University of Science and Technology</div>
    <div class="cv-role">Ph.D. in Electronic and Computer Engineering · Advised by <a href="https://eejzhang.people.ust.hk/home.html">Prof. Jun Zhang</a></div>
  </div>
  <div class="cv-date">2025.09 – Now</div>
</div>

<div class="cv-item">
  <img class="cv-logo" src="images/logos/hitsz.png" alt="HIT Shenzhen">
  <div class="cv-info">
    <div class="cv-org">Harbin Institute of Technology, Shenzhen</div>
    <div class="cv-role">B.Eng. in Information Science and Technology</div>
  </div>
  <div class="cv-date">2021.09 – 2025.06</div>
</div>

</div>

<span class='anchor' id='-experience'></span>
# Experience

<div class="cv-list">

<div class="cv-item">
  <img class="cv-logo" src="images/logos/bytedance.png" alt="ByteDance">
  <div class="cv-info">
    <div class="cv-org">ByteDance · Research Intern</div>
    <div class="cv-note">Pre-training architecture design for scalable, high-fidelity video generation foundation models.</div>
  </div>
  <div class="cv-date">2026.10 – Now</div>
</div>

<div class="cv-item">
  <img class="cv-logo" src="images/logos/vivix.png" alt="Vivix AI">
  <div class="cv-info">
    <div class="cv-org">Vivix AI · Latent Star Research Intern</div>
    <div class="cv-note">Efficient generative models — distillation-based acceleration for real-time / long-horizon joint audio-video generation.</div>
  </div>
  <div class="cv-date">2026.04 – 2026.10</div>
</div>

</div>
