---
permalink: /
title: ""
excerpt: ""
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

<span class='anchor' id='about-me'></span>

I am a BEng student in Computer Science and Technology at Shaoxing University, expecting to graduate in June 2027. My research focuses on **industrial computer vision, robotic perception, and multimodal learning**. I work on weld-defect detection, PCB image registration, and vision-guided robotic soldering. I have also worked on multi-arm coordination at DOBOT and multimodal knowledge graphs at Shaoxing University’s Institute of Artificial Intelligence.

# 🔥 News

- *2026.11*: Published the [WDA-YOLO weld-defect detection paper](https://doi.org/10.1007/s13042-026-03393-x) as first author.
- *2026.10*: Led **Ronghan Technology (融焊科技)** to a [provincial gold award](https://news.usx.edu.cn/info/1016/15482.htm) at the Zhejiang International College Students’ Innovation Competition.
- *2026.08*: Published the [LAKNN–SIFT PCB image registration paper](https://doi.org/10.3390/s26154858) as first author.
- *2025.12*: Named a National College Student Self-Reliance Star.
- *2025.08*: Our team won [national first prize](https://news.usx.edu.cn/info/1016/14415.htm) in the technical track of the 20th China Graduate Electronics Design Competition. I competed as an undergraduate and was interviewed by [CCTV](https://tv.cctv.cn/2025/08/17/VIDEd7ZdNRPLXwFuh8RviEkb250817.shtml).

<span class="anchor" id="publications"></span>

# 📝 Publications

<div class="ws-pub" markdown="0">
<style>
.ws-pub {--ws-ink:#20314a;--ws-dim:#495d71;--ws-accent:#174676;--ws-line:#dce5ed;--ws-soft:#eef4fb;--ws-paper:#fff;color:var(--ws-ink);margin:0 0 2.5rem}
.ws-pub *{box-sizing:border-box}
.ws-pub .ws-pub-heading{display:flex;gap:12px 20px;align-items:baseline;justify-content:space-between;flex-wrap:wrap;margin:0 0 .9rem}
.ws-pub .ws-pub-heading h2{margin:0!important;padding:0;border:0;font-size:1.05rem;font-weight:700;letter-spacing:-.01em}
.ws-pub .ws-profile-links{display:flex;flex-wrap:wrap;gap:12px;font-size:.79rem}
.ws-pub .ws-profile-links a,.ws-pub .ws-paper-title a{color:var(--ws-accent);text-decoration:none}
.ws-pub a:hover{text-decoration:underline}
.ws-pub a:focus-visible{outline:2px solid #4879ab;outline-offset:3px}
.ws-pub .ws-paper{border:1px solid var(--ws-line);border-radius:12px;background:var(--ws-paper);padding:17px 19px;margin:0 0 12px;box-shadow:0 2px 8px rgba(32,49,74,.045);min-width:0}
.ws-pub .ws-paper--feature{display:grid;align-items:start;grid-template-columns:minmax(0,1fr) minmax(0,1.9fr);gap:18px}
.ws-pub .ws-paper-visual{min-width:0;align-self:center}
.ws-pub .ws-paper-visual svg,.ws-pub .ws-paper-visual img{display:block;width:100%;height:auto;border-radius:8px}
.ws-pub .ws-paper-figure{display:block;margin:0;padding:6px 6px 0;background:#fafcfe;border:1px solid #e6edf3;border-radius:8px}
.ws-pub .ws-paper-figure figcaption{display:block;margin:0;padding:5px 3px;color:#536679;font:inherit;font-size:.63rem;line-height:1.28}
.ws-pub .ws-paper-figure figcaption a{color:#375b85}
.ws-pub .ws-paper-body{min-width:0;overflow-wrap:anywhere}
.ws-pub .ws-paper-meta{display:flex;align-items:center;gap:6px 9px;flex-wrap:wrap;margin:0 0 6px;font-size:.66rem;font-weight:650;color:var(--ws-dim)}
.ws-pub .ws-venue{border-radius:4px;padding:3px 7px;background:#213d62;color:#fff;letter-spacing:.03em;line-height:1.3}
.ws-pub .ws-author-role{color:#286254}
.ws-pub .ws-paper-title{margin:0 0 5px!important;padding:0;border:0;color:var(--ws-ink);font-size:.99rem;font-weight:680;line-height:1.36}
.ws-pub .ws-paper-authors,.ws-pub .ws-paper-venue,.ws-pub .ws-paper-summary{margin:0 0 6px!important;font-size:.77rem;line-height:1.47;color:var(--ws-dim)}
.ws-pub .ws-paper-authors strong{color:var(--ws-ink)}
.ws-pub .ws-paper-venue{font-size:.69rem}
.ws-pub .ws-paper-summary{margin-top:8px!important}
.ws-pub .ws-paper-links{display:flex;align-items:center;flex-wrap:wrap;gap:6px;margin-top:9px}
.ws-pub .ws-pill{min-height:29px;display:inline-flex;gap:5px;align-items:center;padding:3px 8px;border-radius:6px;background:var(--ws-soft);border:1px solid var(--ws-line);color:#40566e;font-size:.68rem;line-height:1.22;text-decoration:none;font-weight:570}
.ws-pub .ws-pill-primary{background:#e6f0fc;color:#1c4b7b;border-color:#cfe0f1}
.ws-pub .ws-star-count{display:inline-flex;gap:3px;align-items:center;border-left:1px solid #bdcddd;padding-left:5px}
.ws-pub .ws-star-count>span:first-child{color:#92600e}
.ws-pub .ws-sr-only{position:absolute;width:1px;height:1px;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap}
.ws-pub .ws-other{margin:1.45rem 0 .75rem!important;padding:0;border:0;font-size:.94rem}
.ws-pub .ws-other-list .ws-paper{padding:12px 16px;box-shadow:none;margin-bottom:8px}
.ws-pub .ws-other-list .ws-paper-title{font-size:.88rem}
.ws-pub .ws-pub-note{margin:10px 0 0!important;font-size:.67rem;line-height:1.45;color:var(--ws-dim)}
@media(max-width:620px){.ws-pub .ws-paper--feature{grid-template-columns:minmax(0,1fr);gap:12px}.ws-pub .ws-paper{padding:13px}.ws-pub .ws-paper-visual{max-width:350px;width:100%}.ws-pub .ws-pill{min-height:36px}.ws-pub .ws-paper-title{font-size:.96rem}}
</style>
<div class="ws-pub-heading">
<h2>Featured research</h2>
<div class="ws-profile-links"><a href="https://scholar.google.com/citations?user=iVe68SAAAAAJ">Google Scholar ↗</a><a href="https://orcid.org/0009-0009-0042-0850">ORCID ↗</a></div>
</div>
<article class="ws-paper ws-paper--feature">
<div class="ws-paper-visual"><svg viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<rect width="340" height="180" rx="12" fill="#101e32"/>
<path d="M22 52H318 M22 88H318 M22 124H318 M58 24V146 M108 24V146 M158 24V146 M208 24V146 M258 24V146 M308 24V146" stroke="#243953"/>
<path d="M-5 121C61 109 89 82 142 88S219 106 257 90 305 71 345 66" fill="none" stroke="#2a4964" stroke-width="32"/>
<path d="M-5 121C61 109 89 82 142 88S219 106 257 90 305 71 345 66" fill="none" stroke="#51718a" stroke-width="2" stroke-dasharray="3 6"/>
<g fill="none" stroke="#74e3ca" stroke-width="1.7"><rect x="78" y="83" width="29" height="24" rx="3"/><rect x="180" y="87" width="31" height="25" rx="3"/><rect x="256" y="75" width="28" height="23" rx="3"/></g>
<g fill="#a7efdf"><circle cx="93" cy="95" r="3"/><circle cx="194" cy="100" r="3"/><circle cx="274" cy="85" r="3"/></g>
<text x="18" y="157" fill="#e0f3fa" font-size="14" font-family="system-ui" font-weight="650">WDA-YOLO</text><text x="322" y="157" text-anchor="end" fill="#afc2d5" font-size="9" font-family="system-ui" letter-spacing="1">ILLUSTRATION</text></svg></div>
<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">IJMLC 2026</span><span class="ws-author-role">First author</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1007/s13042-026-03393-x">Dynamic interactive detection for industrial weld defects via multi-scale feature decoupling and task alignment</a></h3>
<p class="ws-paper-authors"><strong>Wenjie Su</strong>, En Fan, Ningyao Yu, Ruohan Wang, Zhaoxi Fang, Turesunjiang Yimamu</p>
<p class="ws-paper-venue">International Journal of Machine Learning and Cybernetics · 17 · Article 540</p>
<p class="ws-paper-summary">WDA-YOLO detects small, low-contrast weld defects. It improves mAP@0.5:0.95 by <strong>3.74 percentage points</strong> over YOLOv11n on the study dataset.</p>
<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1007/s13042-026-03393-x" aria-label="Read: Dynamic interactive detection for industrial weld defects via multi-scale feature decoupling and task alignment">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1007/s13042-026-03393-x" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>0</b></span>

<a class="ws-pill ws-star" href="https://github.com/SUWJTech/weldyolo" title="Stars for the related WeldVision demo, not an official paper implementation">Related demo <span class="ws-star-count"><span aria-hidden="true">★</span> <b>0</b><span class="ws-sr-only"> GitHub stars</span></span></a>
</div>
</div>
</article>
<article class="ws-paper ws-paper--feature">
<div class="ws-paper-visual"><figure class="ws-pub-figure">
<a href="https://doi.org/10.3390/s26154858" aria-label="Open the Sensors paper and its figures"><img src="https://mdpi-res.com/sensors/sensors-26-04858/article_deploy/html/images/sensors-26-04858-g001-550.jpg" width="550" loading="lazy" decoding="async" alt="PCB robotic soldering system, mechanical layout, and system architecture"></a>
<figcaption>Su et al., Fig. 1 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure></div>
<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">Sensors 2026</span><span class="ws-author-role">First author</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.3390/s26154858">A Hardware–Software Integrated PCB Image Registration Method Based on Local Adaptive KNN and SIFT</a></h3>
<p class="ws-paper-authors"><strong>Wenjie Su</strong>, En Fan, Jilong Wang, Siyu Ling, Zhaoxi Fang</p>

<p class="ws-paper-summary">Training-free LAKNN–SIFT registration combines adaptive feature matching with robotic imaging for PCB alignment.</p>
<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.3390/s26154858" aria-label="Read: A Hardware–Software Integrated PCB Image Registration Method Based on Local Adaptive KNN and SIFT">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.3390/s26154858" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>1</b></span>
<a class="ws-pill" href="https://www.mdpi.com/1424-8220/26/15/4858">Open access <span aria-hidden="true">↗</span></a>

</div>
</div>
</article>
<article class="ws-paper ws-paper--feature">
<div class="ws-paper-visual"><svg viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<rect width="340" height="180" rx="12" fill="#172545"/>
<g stroke="#2e4268"><path d="M30 40H310 M30 65H310 M30 90H310 M30 115H310 M65 24V132 M115 24V132 M165 24V132 M215 24V132 M265 24V132"/></g>
<path d="M42 102L87 67 134 92 186 45 237 74 284 45 M87 67L126 37 186 45 209 111 237 74 297 110 M42 102L134 92 209 111 297 110" stroke="#789afa" stroke-width="2" fill="none"/>
<path d="M134 92L186 45 237 74" stroke="#a6f5d1" stroke-width="3" fill="none"/>
<g fill="#a5bbff"><circle cx="42" cy="102" r="5"/><circle cx="87" cy="67" r="6"/><circle cx="126" cy="37" r="5"/><circle cx="209" cy="111" r="5"/><circle cx="284" cy="45" r="5"/><circle cx="297" cy="110" r="4"/></g>
<g fill="#a6f5d1"><circle cx="134" cy="92" r="6"/><circle cx="186" cy="45" r="8"/><circle cx="237" cy="74" r="6"/></g>
<text x="18" y="157" fill="#e0ebff" font-size="14" font-family="system-ui" font-weight="650">AGFTNet</text><text x="322" y="157" text-anchor="end" fill="#bac9e9" font-size="9" font-family="system-ui" letter-spacing="1">ILLUSTRATION</text></svg></div>
<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">IEEE WFCS 2026</span><span class="ws-author-role">First author</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1109/WFCS67029.2026.11511602">AGFTNet: Learning Reliable Spatio-Temporal Risk Patterns From Sparse Data for Urban Traffic Accident Early Warning Systems</a></h3>
<p class="ws-paper-authors"><strong>Wenjie Su</strong>, En Fan, Qi Li, Zhaoxi Fang, Yifan Huang, Yuxuan Chen</p>
<p class="ws-paper-venue">IEEE International Conference on Factory Communication Systems · pp. 1–5</p>
<p class="ws-paper-summary">A spatio-temporal graph model for learning road-accident risk patterns from sparse urban traffic data.</p>
<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1109/WFCS67029.2026.11511602" aria-label="Read: AGFTNet: Learning Reliable Spatio-Temporal Risk Patterns From Sparse Data for Urban Traffic Accident Early Warning Systems">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1109/wfcs67029.2026.11511602" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>0</b></span>


</div>
</div>
</article>
<h2 class="ws-other">More publications</h2>
<div class="ws-other-list">
<article class="ws-paper">

<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">Neural Networks 2026</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1016/j.neunet.2026.108927">Privacy emotion recognition in artificial intelligence: Research frontiers, key challenges, and prospects</a></h3>
<p class="ws-paper-authors">Panjun Sun, Hao Yu, <strong>Wenjie Su</strong>, Yule Wu</p>


<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1016/j.neunet.2026.108927" aria-label="Read: Privacy emotion recognition in artificial intelligence: Research frontiers, key challenges, and prospects">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1016/j.neunet.2026.108927" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>0</b></span>


</div>
</div>
</article>
<article class="ws-paper">

<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">IEEE OJIA 2026</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1109/OJIA.2026.3670022">Multiobjective Layered Optimization Analysis of Noncontact Integrated Permanent Magnet Vernier Motor for Deep-Sea Joint Motor</a></h3>
<p class="ws-paper-authors">Qiushuo Chen, <strong>Wenjie Su</strong>, Junlei Chen, Ying Fan, Yiming Fang</p>


<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1109/OJIA.2026.3670022" aria-label="Read: Multiobjective Layered Optimization Analysis of Noncontact Integrated Permanent Magnet Vernier Motor for Deep-Sea Joint Motor">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1109/ojia.2026.3670022" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>0</b></span>


</div>
</div>
</article>
<article class="ws-paper">

<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">IEEE EIECC 2025</span><span class="ws-author-role">First author</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1109/EIECC67963.2025.11409689">An End-to-End Detection and Segmentation Model for Container Surface Damage Based on YOLOv11</a></h3>
<p class="ws-paper-authors"><strong>Wenjie Su</strong>, Ningyao Yu</p>


<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1109/EIECC67963.2025.11409689" aria-label="Read: An End-to-End Detection and Segmentation Model for Container Surface Damage Based on YOLOv11">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1109/eiecc67963.2025.11409689" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>1</b></span>


</div>
</div>
</article>
<article class="ws-paper">

<div class="ws-paper-body">
<div class="ws-paper-meta"><span class="ws-venue">IEEE IoTAAI 2025</span></div>
<h3 class="ws-paper-title"><a href="https://doi.org/10.1109/IoTAAI66837.2025.11213497">Autonomous Localization Methods for Greenhouse Robot Navigation in Uncertain Environments: A Review</a></h3>
<p class="ws-paper-authors">Junqi Gong, En Fan, Zhenxin Wu, <strong>Wenjie Su</strong></p>


<div class="ws-paper-links">
<a class="ws-pill ws-pill-primary" href="https://doi.org/10.1109/IoTAAI66837.2025.11213497" aria-label="Read: Autonomous Localization Methods for Greenhouse Robot Navigation in Uncertain Environments: A Review">Paper <span aria-hidden="true">↗</span></a>
<span class="ws-pill ws-metric" data-paper-doi="10.1109/iotaai66837.2025.11213497" title="Citations indexed by Crossref"><span aria-hidden="true">◉</span> Citations <b>1</b></span>


</div>
</div>
</article>
</div>
<p class="ws-pub-note">Citation counts are from <a href="https://www.crossref.org/documentation/retrieve-metadata/rest-api/">Crossref</a> and may differ from Google Scholar. Stars refer only to the linked GitHub demo.</p>
<script>
(function () {
  'use strict';
  var root = document.querySelector('.ws-pub');
  if (!root || !window.fetch || !window.AbortController) return;
  var chips = Array.from(root.querySelectorAll('[data-paper-doi]'));
  var query = new URLSearchParams({
    filter: chips.map(function (chip) { return 'doi:' + chip.dataset.paperDoi; }).join(','),
    select: 'DOI,is-referenced-by-count', rows: String(chips.length)
  });
  function json(url) {
    var controller = new AbortController();
    var timer = setTimeout(function () { controller.abort(); }, 6500);
    return fetch(url, {signal:controller.signal,credentials:'omit',referrerPolicy:'no-referrer'})
      .then(function (response) { if (!response.ok) throw Error('Metric unavailable'); return response.json(); })
      .finally(function () { clearTimeout(timer); });
  }
  function valid(n) { return Number.isInteger(n) && n >= 0; }
  if (chips.length) {
    json('https://api.crossref.org/works?' + query).then(function (data) {
      if (!data.message || !Array.isArray(data.message.items)) return;
      var counts = new Map(data.message.items.map(function (item) {
        return [String(item.DOI).toLowerCase(), item['is-referenced-by-count']];
      }));
      chips.forEach(function (chip) {
        var n = counts.get(chip.dataset.paperDoi);
        if (valid(n)) chip.querySelector('b').textContent = String(n);
      });
    }).catch(function () {});
  }
  json('https://api.github.com/repos/SUWJTech/weldyolo').then(function (data) {
    var star = root.querySelector('.ws-star-count b');
    if (star && valid(data.stargazers_count)) star.textContent = String(data.stargazers_count);
  }).catch(function () {});
})();
</script>
</div>

# Patents and Software

First-listed inventor on three granted Chinese invention patents:

- [CN121258972B](https://patents.google.com/patent/CN121258972B/zh): Industrial weld-defect detection based on feature decoupling and task alignment.
- [CN121492074B](https://patents.google.com/patent/CN121492074B/zh): Dynamic repair welding based on weld-quality assessment.
- [CN121563976B](https://patents.google.com/patent/CN121563976B/zh): Weld-defect detection based on multimodal data fusion.

First-listed copyright holder on 11 registered software works, including a robotic-arm control interface and the XRobot counselling skills training system.

# 🎖 Honors and Awards
- *2026.04*: National Bronze, 3rd National College Students’ Career Planning Competition (Growth Track).
- *2026.10*: [Provincial Gold, Zhejiang International College Students’ Innovation Competition](https://news.usx.edu.cn/info/1016/15482.htm), higher-education main track; project lead, **Ronghan Technology (融焊科技)**.
- National Scholarship Special Review Award; Zhejiang Provincial Government Scholarship; University Comprehensive First-Class Scholarship.
- *2023.11* The First College Students' Career Planning Competition, 🥇First Prize. 
- *2024.01* National College Students' IT Skills Competition, 🥇First Prize.
- *2024.11* The Second College Students' Career Planning Competition, 🥇First Prize.
- *2025.06* Zhejiang Province College Students' Robot Creativity Competition, 🥇First Prize.
- *2025.06* The 19th "Challenge Cup" College Students' Extracurricular Academic Works Competition, 🥇Gold Award.
- *2025.08* China International College Students Innovation Competition, 🥇Gold Award.
- *2025.08* China International College Students Innovation Competition, 🥉Bronze Award.
- *2025.08* The 20th China Postgraduate Electronic Design Contest, 🥇National First Prize.
- *2025.11* The 19th "Challenge Cup" National College Students' Extracurricular Academic Works Competition, "Artificial Intelligence" Track, 🥇National Special Prize.
- *2025.12* The 3rd National College Students’ Career Planning Competition, Provincial Gold.

<span class="anchor" id="-educations"></span>

# 📖 Education

- **Shaoxing University**, School of Intelligent Engineering. BEng in Computer Science and Technology, September 2023 to June 2027 (expected). Academic rank: 1/96.

# 💬 Projects

- **Robotic spot-welding guidance** (project lead, 2023–2026): Developed vision algorithms and integrated PCB registration, multimodal perception, and fixtureless welding guidance.
- **Tibetan–Chinese educational robot** (technical lead, 2024–2025): Built language data and integrated speech recognition, understanding, and translation for code-switched interactions. The team earned the national grand prize in the 19th Challenge Cup AI+ special track. The outreach initiative received commendations from the Communist Youth League Central Committee and the Ministry of Education.
- **Deep-sea cable-laying and exploration robot** (core developer, 2026): Worked on multiobjective motor optimization and coupled-field simulation.

### Other funded projects

- National Undergraduate Innovation and Entrepreneurship Training Programme: autonomous decision-making and coordination for robotic arms on flexible production lines (project lead).
- Zhejiang Xinmiao Talents Programme: an AI- and GIS-based farm adoption project (project lead).
- *2024.10*, The 2024 National College Students' Innovation and Entrepreneurship Training Program, Construction and development of a traditional Chinese culture education platform based on knowledge payment.
- *2024.10*, The 2024 National College Students' Innovation and Entrepreneurship Training Program, Research on Strategies for Promoting Mental Health of Rural Elderly under the Goal of Common Prosperity.
- *2024.10*, The 2024 National College Students' Innovation and Entrepreneurship Training Program, Listening to the Heart of Aging: The Concept, Measurement and Intervention of Active Solitude in the Elderly.
- *2024.10*, The 2024 National College Students' Innovation and Entrepreneurship Training Program, Research on the Influence Mechanism and Educational Strategies of Loneliness Stigma on Cultural Adaptation of International Students in China. 
- *2025.03*, Zhejiang Province College Students' Scientific and Technological Innovation Activity Plan 2025 (New Seedling Talent Plan), A psychological counseling practice robot based on artificial intelligence.
- *2025.10*, The 2025 National College Students' Innovation and Entrepreneurship Training Program, Spot welding robot guidance system based on multimodal information fusion.

<span class="anchor" id="-internships"></span>

# 💻 Research and Industry Experience

- **Shaoxing Yueke Intelligent Equipment Co., Ltd.** · Founder · May 2026–present. Lead engineering validation and partner coordination for robotic welding and intelligent equipment.
- **Institute of Artificial Intelligence, Shaoxing University** · Researcher · October 2025–present. Research multimodal knowledge graphs and digital twins; contributed to a system deployed at Keqiao District Archives.
- **[DOBOT](https://dobot.cn/)** · R&D Intern · December 2025–March 2026. Supported task allocation, trajectory execution, and cooperative multi-arm testing.
- **[China Duty Free Group](https://www.cdfg.com.cn/)** · Product Intern · May–September 2025. Investigated warehouse workflows and supported automated guided vehicle integration tests.
- **Don State Technical University** · Research Assistant · November 2024–March 2025. Developed core XRobot training functions and supported cross-cultural research.
- **Zhejiang Jinggong Navigation Technology Co., Ltd.** · R&D Intern · March–June 2024. Supported industrial robot, vision, and end-effector integration and production-line validation.
- **[Jizhi Yuanchuang (GeekCreation)](https://geekopen.com/)** · Founder · March 2024–present. Coordinate delivery of AI and digital-system projects.
