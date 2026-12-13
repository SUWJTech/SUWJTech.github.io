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

[Google Scholar](https://scholar.google.com/citations?user=iVe68SAAAAAJ) · [ORCID](https://orcid.org/0009-0009-0042-0850)

<!-- paper-box layout from RayeRen/AcadHomepage (MIT; see LICENSE). -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Sensors 2026</div><img src='https://mdpi-res.com/sensors/sensors-26-04858/article_deploy/html/images/sensors-26-04858-g001-550.jpg' alt="PCB robotic soldering system, mechanical layout, and system architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Hardware–Software Integrated PCB Image Registration Method Based on Local Adaptive KNN and SIFT](https://doi.org/10.3390/s26154858)

**Wenjie Su**, En Fan, Jilong Wang, Siyu Ling, Zhaoxi Fang

[**Open access**](https://doi.org/10.3390/s26154858) · <strong><span data-paper-doi="10.3390/s26154858">Citations: <span class="citation-count">1</span></span></strong>
- Figure 1 from Su et al., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
</div>
</div>

- [Dynamic interactive detection for industrial weld defects via multi-scale feature decoupling and task alignment](https://doi.org/10.1007/s13042-026-03393-x). **Wenjie Su**, En Fan, Ningyao Yu, Ruohan Wang, Zhaoxi Fang, Turesunjiang Yimamu. **International Journal of Machine Learning and Cybernetics, 2026** · <strong><span data-paper-doi="10.1007/s13042-026-03393-x">Citations: <span class="citation-count">0</span></span></strong> · [**Related demo** ![GitHub stars for WeldVision YOLO](https://img.shields.io/github/stars/SUWJTech/weldyolo?style=social)](https://github.com/SUWJTech/weldyolo)
- [AGFTNet: Learning Reliable Spatio-Temporal Risk Patterns From Sparse Data for Urban Traffic Accident Early Warning Systems](https://doi.org/10.1109/WFCS67029.2026.11511602). **Wenjie Su**, En Fan, Qi Li, Zhaoxi Fang, Yifan Huang, Yuxuan Chen. **IEEE WFCS 2026** · <strong><span data-paper-doi="10.1109/wfcs67029.2026.11511602">Citations: <span class="citation-count">0</span></span></strong>
- [Privacy emotion recognition in artificial intelligence: Research frontiers, key challenges, and prospects](https://doi.org/10.1016/j.neunet.2026.108927). Panjun Sun, Hao Yu, **Wenjie Su**, Yule Wu. **Neural Networks 2026** · <strong><span data-paper-doi="10.1016/j.neunet.2026.108927">Citations: <span class="citation-count">0</span></span></strong>
- [Multiobjective Layered Optimization Analysis of Noncontact Integrated Permanent Magnet Vernier Motor for Deep-Sea Joint Motor](https://doi.org/10.1109/OJIA.2026.3670022). Qiushuo Chen, **Wenjie Su**, Junlei Chen, Ying Fan, Yiming Fang. **IEEE OJIA 2026** · <strong><span data-paper-doi="10.1109/ojia.2026.3670022">Citations: <span class="citation-count">0</span></span></strong>
- [An End-to-End Detection and Segmentation Model for Container Surface Damage Based on YOLOv11](https://doi.org/10.1109/EIECC67963.2025.11409689). **Wenjie Su**, Ningyao Yu. **IEEE EIECC 2025** · <strong><span data-paper-doi="10.1109/eiecc67963.2025.11409689">Citations: <span class="citation-count">1</span></span></strong>
- [Autonomous Localization Methods for Greenhouse Robot Navigation in Uncertain Environments: A Review](https://doi.org/10.1109/IoTAAI66837.2025.11213497). Junqi Gong, En Fan, Zhenxin Wu, **Wenjie Su**. **IEEE IoTAAI 2025** · <strong><span data-paper-doi="10.1109/iotaai66837.2025.11213497">Citations: <span class="citation-count">1</span></span></strong>

<small>Citation counts from <a href="https://www.crossref.org/">Crossref</a>.</small>

<script>
(function () {
  'use strict';
  var root = document;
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
        if (valid(n)) chip.querySelector('.citation-count').textContent = String(n);
      });
    }).catch(function () {});
  }
})();
</script>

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
