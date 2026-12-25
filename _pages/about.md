---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm Zhuoran Zhao, a third-year Ph.D. candidate in Computational Media and Arts at The Hong Kong University of Science and Technology (Guangzhou), supervised by [Prof. Pan Hui](https://panhui.people.ust.hk/) and [Prof. Anyi Rao](https://anyirao.com/). I am currently a visiting student at [MMLab@HKUST](https://mmlab-hkust.github.io/). My research interests are mainly in Interactive Video World Models and 3D Computer Vision. Before that, I received my master's degree in Computer Science (AI Specialization) at National University of Singapore (NUS), supervised by [Prof. Angela Yao](https://www.comp.nus.edu.sg/~ayao/) and [Dr. Linlin Yang](https://mu4yang.com/). I received my B.Eng degree in Software Engineering from South China University of Technology (SCUT).

## Recent News
- Dec 2026: We release [SolarWM-Lite](https://junchao-cs.github.io/SolarWM-Web/) — real-time interactive video with stereo audio, trained on less than 5% of SolarWM's data. Code, weights and data are open-sourced.
- Dec 2026: [Mask Forcing](https://alicezrzhao.github.io/mask_forcing/) and [SPAD](https://refkxh.github.io/SPAD_Webpage/) are accepted by ICLR 2027!
- Nov 2026: We release [SolarWM-H3 Memory](https://solarx-team.github.io/SolarWM-H3-Memory), improving long-term scene consistency and preserving visual details across revisits.
- Oct 2026: We release [SolarWM-H3 Realtime](https://solarx-team.github.io/SolarWM-H3-Realtime/), enabling low-latency interactive video generation from an image and a prompt, with real-time camera control.
- Sep 2026: Our paper <a href="https://alicezrzhao.github.io/mask_forcing/">Mask Forcing</a> is now available on arXiv!
- Sep 2026: Released [SolarWM](https://junchao-cs.github.io/SolarWM-Web/) — open data and scalable training for long-horizon video world models.
- May 2026: One paper is accepted to ICML 2026.
- Feb 2026: One paper is accepted to CVPR 2026.
- Jan 2026: Two papers are accepted to ICLR 2026. See you in Rio de Janeiro!
- June 2025: I will attend the [Experimental Model Auditing via Controllable Synthesis workshop](https://sites.google.com/view/emacs2025) and [Rhobin workshop](https://rhobin-challenge.github.io/index.html) at CVPR as "invited poster"!
- Feb 2025: One paper is accepted to CVPR 2025. See you in Nashville!
- Sep 2024: One paper is accepted to SIGGRAPH Asia 2024 Educator's Forum. See you in Tokyo!
- Jul 2024: One paper is accepted to SIGGRAPH Asia 2024.
- Jul 2023: One paper is accepted to GCPR 2023.
- June 2023: One paper is accepted to AAAI 2023 Summer Symposium - AI x Metaverse, with **Best Paper Award**.

## Selected Papers
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/mask_forcing.gif" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Mask Forcing: Improving Autoregressive Video Diffusion Distillation via Dual-Noise Masking Rollout</strong></p>
        <p><strong>Zhuoran Zhao</strong>, Shengju Qian, Tongtong Liang, Xianghao Kong, Songchun Zhang, Junchao Huang, Guian Fang, Xin Wang, Pan Hui, Anyi Rao</p>
        <p>ICLR, 2027.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="delaprada/Mask-Forcing" href="https://github.com/delaprada/Mask-Forcing" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/pdf/2609.09123">Paper</a>][<a href="https://alicezrzhao.github.io/mask_forcing/">Project Page</a>] [<a href="https://github.com/delaprada/Mask-Forcing">Code</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <img src="../images/solarwm_lite.gif" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>SolarWM-Lite: Less Is More for Interactive World Models</strong></p>
        <p>Junchao Huang, Shengju Qian, Zixin Zhang, <strong>Zhuoran Zhao</strong>, Guian Fang, Dongyue Lu, Xinye Li, Yue Su, Xianghao Kong, Yihua Du, Zhuotao Tian, Xinting Hu, Shaoshuai Shi, Xin Wang, Li Jiang</p>
        <p>Technical Report, 2026.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="Junchao-cs/SolarWM" href="https://github.com/Junchao-cs/SolarWM" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/pdf/2612.39765">Paper</a>] [<a href="https://junchao-cs.github.io/SolarWM-Web/">Project Page</a>] [<a href="https://github.com/Junchao-cs/SolarWM">Code</a>] [<a href="https://huggingface.co/junchaoh-cs/SolarWM-Lite-H3-33B">Weights</a>] [<a href="https://huggingface.co/datasets/junchaoh-cs/SolarWM-Lite-Data">Data</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <img src="../images/spad.gif" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Eliminating Context and Timestep Redundancy from Autoregressive Video Diffusion</strong></p>
        <p>Xianghao Kong, Shengju Qian, <strong>Zhuoran Zhao</strong>, Songchun Zhang, Junchao Huang, Songlin Yang, Xin Wang, Anyi Rao</p>
        <p>ICLR, 2027.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="refkxh/SPAD" href="https://github.com/refkxh/SPAD" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://openreview.net/pdf?id=2b0M6Vi88P">Paper</a>] [<a href="https://refkxh.github.io/SPAD_Webpage/">Project Page</a>] [<a href="https://github.com/refkxh/SPAD">Code</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/solarwm.webp" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>SolarWM: Open Data and Scalable Training for Long-Horizon Video World Models</strong></p>
        <p>Junchao Huang, Guian Fang, Shengju Qian, Xianghao Kong, <strong>Zhuoran Zhao</strong>, Wei Huang, Yihua Du, Zixin Zhang, Justin Cui, Yuchao Gu, Yukang Chen, Xinting Hu, Tianyu He, Shaoshuai Shi, Zhuotao Tian, Xin Wang, Mike Zheng Shou, Li Jiang</p>
        <p>Technical Report, 2026.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="Junchao-cs/SolarWM" href="https://github.com/Junchao-cs/SolarWM" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/pdf/2609.02886">Paper</a>][<a href="https://junchao-cs.github.io/SolarWM-Web/">Project Page</a>] [<a href="https://github.com/Junchao-cs/SolarWM">Code</a>] [<a href="https://huggingface.co/datasets/junchaoh-cs/SolarWM-Data">Data</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/icml.png" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Threshold-Guided Optimization for Visual Generative Models</strong></p>
        <p>Jinbin Bai, Yu Lei, Qingyu Shi, Aosong Feng, Yi Xin, <strong>Zhuoran Zhao</strong>, Fei Shen, Kaidong Yu, Xiangtai Li</p>
        <p>ICML, 2026.</p>
        <p>[<a href="https://arxiv.org/pdf/2605.04653">Paper</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/bico.gif" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Composing Concepts from Images and Videos via Concept-prompt Binding</strong></p>
        <p>Xianghao Kong, Zeyu Zhang, Yuwei Guo, <strong>Zhuoran Zhao</strong>, Songchun Zhang, Anyi Rao</p>
        <p>CVPR, 2026. <strong>(highlight)</strong><span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="refkxh/bico" href="https://github.com/refkxh/bico" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/abs/2512.09824">Paper</a>] [<a href="https://refkxh.github.io/BiCo_Webpage/">Project Page</a>] [<a href="https://github.com/refkxh/bico">Code</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/sesahand.jpg" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>SesaHand: Enhancing 3D Hand Reconstruction via Controllable Generation with Semantic and Structural Alignment</strong></p>
        <p><strong>Zhuoran Zhao</strong>, Xianghao Kong, Linlin Yang, Zheng Wei, Pan Hui, Anyi Rao</p>
        <p>ICLR, 2026.</p>
        <p>[<a href="https://openreview.net/pdf?id=sKMgGQQy7g">Openreview</a>] [<a href="https://alicezrzhao.github.io/sesahand">Project Page</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/muddit.png" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Muddit: Liberating Generation Beyond Text-to-Image with a Unified Discrete Diffusion Model</strong></p>
        <p>Qingyu Shi, Jinbin Bai, <strong>Zhuoran Zhao</strong>, Wenhao Chai, Kaidong Yu, Jianzong Wu, Shuangyong Song, Yunhai Tong, Xiangtai Li, Xuelong Li, Shuicheng Yan</p>
        <p>ICLR, 2026.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="M-E-AGI-Lab/Muddit" href="https://github.com/M-E-AGI-Lab/Muddit" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/pdf/2505.23606">Paper</a>] [<a href="https://github.com/M-E-AGI-Lab/Muddit">Code</a>]</p>
    </div>
</div>
<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/cvpr.png" alt="" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>Analyzing the Synthetic-to-Real Domain Gap in 3D Hand Pose Estimation</strong></p>
        <p><strong>Zhuoran Zhao</strong>, Linlin Yang, Pengzhan Sun, Pan Hui, Angela Yao</p>
        <p>CVPR, 2025.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="delaprada/HandSynthesis" href="https://github.com/delaprada/HandSynthesis" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/pdf/2503.19307">Paper</a>] [<a href="https://github.com/delaprada/HandSynthesis">Code</a>]</p>
    </div>
</div>
<!-- <div style="display: flex; align-items: center; margin-bottom: 30px;"> -->
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <!-- <img src="../images/platform2.png" alt="" width="35%" style="margin-right: 30px;"/> -->
    <!-- <div style="line-height: 1.5;"> -->
        <!-- <p><strong>Embodied AI-Guided Interactive Digital Teacher for Education</strong></p> -->
        <!-- <p><strong>Zhuoran Zhao</strong>*, Zhizhuo Yin*, Jia Sun, Pan Hui</p> -->
        <!-- <p>SIGGRAPH Asia, 2024 Educator's Forum.</p> -->
        <!-- <p>[<a href="https://dl.acm.org/doi/10.1145/3680533.3697070">Paper</a>]</p> -->
        <!-- <p>Our system was used in the CMAA5025 Social Media for Creativity Spring Course!</p> -->
    <!-- </div> -->
<!-- </div> -->

<div style="display: flex; align-items: center; margin-bottom: 30px;">
  <!-- <video controls autoplay width="30%" style="margin-right: 30px;">
    <source src="../images/infnerf.mp4" type="video/mp4">
  </video> -->
  <img src="../images/infnerf.gif" alt="HiFiHR Image" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>InfNeRF: Towards Infinite Scale NeRF Rendering with O(log n) Space Complexity</strong></p>
        <p>Jiabin Liang, Lanqing Zhang, <strong>Zhuoran Zhao</strong>, Xiangyu Xu</p>
        <p>SIGGRAPH Asia, 2024.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="sail-sg/InfNeRF" href="https://github.com/sail-sg/InfNeRF" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://dl.acm.org/doi/pdf/10.1145/3680528.3687646">Paper</a>] [<a href="https://jiabinliang.github.io/InfNeRF.io/">Project Page</a>] [<a href="https://github.com/sail-sg/InfNeRF.git">Code</a>]</p>
    </div>
</div>

<div style="display: flex; align-items: center; margin-bottom: 30px;">
    <img src="../images/gcpr.png" alt="HiFiHR Image" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p><strong>HiFiHR: Enhancing 3D Hand Reconstruction from a Single Image via High-Fidelity Texture</strong></p>
        <p>Jiayin Zhu, <strong>Zhuoran Zhao</strong>, Linlin Yang, Angela Yao</p>
        <p>German Conference on Pattern Recognition (GCPR), 2023.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="viridityzhu/HiFiHR" href="https://github.com/viridityzhu/HiFiHR" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p>[<a href="https://arxiv.org/abs/2308.13628">Paper</a>] [<a href="https://github.com/viridityzhu/HiFiHR">Code</a>]</p>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <img src="../images/conductor.gif" alt="HiFiHR Image" width="35%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p style="margin: 10;"><strong>Taming Diffusion Models for Music-driven Conducting Motion Generation</strong></p>
        <p style="margin: 10;"><strong>Zhuoran Zhao</strong>*, Jinbin Bai*, Delong Chen, Debang Wang, Yubo Pan</p>
        <p style="margin: 10;">AAAI Symposia Proceedings <strong>Best Paper Award</strong>, 2023.<span class="paper-metrics"><a class="paper-metric paper-metric-github" data-github-repo="viiika/Diffusion-Conductor" href="https://github.com/viiika/Diffusion-Conductor" target="_blank" rel="noopener noreferrer" aria-label="GitHub stars" hidden><span class="paper-metric-value"></span></a></span></p>
        <p style="margin: 10;">[<a href="https://arxiv.org/abs/2306.10065">Paper</a>] [<a href="https://github.com/viiika/Diffusion-Conductor">Code</a>]</p>
    </div>
</div>

<br>

## Experience
<div style="display: flex; align-items: center;">
    <img src="../images/lightspeed.png" alt="HiFiHR Image" width="25%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p style="margin: 10;"><strong>LightSpeed Studios, Tencent</strong></p>
        <p style="margin: 10;">Research Intern</p>
        <p style="margin: 10;">Topic: Real-time interactive video world model</p>
        <p style="margin: 10;">March 2026 - present</p>
    </div>
</div>

<br>

<div style="display: flex; align-items: center;">
    <img src="../images/sea.jpeg" alt="HiFiHR Image" width="25%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p style="margin: 10;"><strong>Sea AI Lab</strong></p>
        <p style="margin: 10;">Research Engineer Intern</p>
        <p style="margin: 10;">Topic: Large-scale 3D Scene Reconstruction</p>
        <p style="margin: 10;">Aug 2023 - Dec 2023</p>
    </div>
</div>

<br>

<div style="display: flex; align-items: center;">
    <img src="../images/tencent.png" alt="HiFiHR Image" width="25%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p style="margin: 10;"><strong>Tencent</strong></p>
        <p style="margin: 10;">Frontend Developer</p>
        <p style="margin: 10;">July 2021 - July 2022</p>
    </div>
</div>



<!-- ## Preprint

<div style="display: flex; align-items: center;">
    <img src="../images/conductor.gif" alt="HiFiHR Image" width="30%" style="margin-right: 30px;"/>
    <div style="line-height: 1.5;">
        <p style="margin: 10;"><strong>Muddit: Liberating Generation Beyond Text-to-Image with a Unified Discrete Diffusion Model</strong></p>
        <p style="margin: 10;">Qingyu Shi, Jinbin Bai, <strong>Zhuoran Zhao</strong>, Wenhao Chai, Kaidong Yu, Jianzong Wu, Shuangyong Song, Yunhai Tong, Xiangtai Li, Xuelong Li, Shuicheng Yan</p>
        <p style="margin: 10;">[<a href="https://arxiv.org/abs/2306.10065">Paper</a>]
    </div>
</div> -->

<!-- - HiFiHR: Enhancing 3D Hand Reconstruction from a Single Image via High-Fidelity Texture 
  Jiayin Zhu, **Zhuoran Zhao**, Linlin Yang, Angela Yao  
  German Conference on Pattern Recognition (GCPR), 2023.  
  [Paper](https://arxiv.org/abs/2308.13628) / [Code](https://github.com/viridityzhu/HiFiHR) -->

<!-- - Taming Diffusion Models for Music-driven Conducting Motion Generation  
  **Zhuoran Zhao**, Jinbin Bai, Delong Chen, Debang Wang, Yubo Pan  
  AAAI symposia proceedings, 2023.  
  [Paper](https://arxiv.org/abs/2306.10065) / [Code](https://github.com/viiika/Diffusion-Conductor) -->

## Academic Service
- Organizer of the [CVEU Workshop](https://cveu.github.io/) at SIGGRAPH Asia 2026
- Reviewer for ICLR, CVPR, ECCV, AAAI, Siggraph Asia, Pacific Graphics
