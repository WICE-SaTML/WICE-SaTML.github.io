---
layout: default

---
<style>
.nav-dropdown {
  position: relative;
  display: inline-flex;
  align-items: center;
}

.site-nav .nav-dropdown-menu {
  display: none !important;
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  background: #ffffff;
  border: 1px solid #e1e4e8;
  border-radius: 6px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  padding: 0.4rem 0;
  min-width: 210px;
  z-index: 20;
}

.nav-dropdown-menu a {
  padding: 0.45rem 1rem !important;
  white-space: nowrap;
  text-align: left;
}

.site-nav .nav-dropdown:hover .nav-dropdown-menu,
.site-nav .nav-dropdown:focus-within .nav-dropdown-menu {
  display: flex !important;
  flex-direction: column !important;
}
</style>
<nav class="site-nav"> 
  <a href="#overview">Overview</a>

  <div class="nav-dropdown">
    <a href="#call-for-papers" class="nav-dropdown-toggle">Call for Papers ▾</a>
    <div class="nav-dropdown-menu">
      <a href="#submission-site">Submission</a>
      <a href="#important-dates">Important Dates</a>
    </div>
  </div>

  <div class="nav-dropdown">
    <a href="#organizers" class="nav-dropdown-toggle">Organizers ▾</a>
    <div class="nav-dropdown-menu">
      <a href="#program-committee">Program Committee</a>
      <a href="#contact">Contact</a>
    </div>
  </div>

  <div class="nav-dropdown">
    <a href="#program" class="nav-dropdown-toggle">Program ▾</a>
    <div class="nav-dropdown-menu">
      <a href="#keynotes">Keynotes</a>
      <a href="#accepted-papers">Accepted Papers</a>
    </div>
  </div>

  <a href="#journal-special-issue">Journal Special Issue</a>
</nav>

# 1st Workshop on Incentives and Contribution Evaluation (WICE 2027)
{: .centered }

*Reykjavík, Iceland — May 3, 2027*
{: .centered }

*A workshop co-located with [SaTML](https://satml.org/) 2027.*
{: .centered }

<figure class="scale-figure">
  <img src="{{ '/assets/images/WICE-logo.svg' | relative_url }}"
       alt="Animated balance scale titled Fair Reward for Fair Contribution, tipping into balance between a pan of data contributions and a pan holding a reward token"
       style="width: 20%; max-width: 200px; height: auto;">
</figure>

<div class="satml-banner">
  <img src="{{ '/assets/images/satml-banner_2.png' | relative_url }}" alt="5th IEEE Conference on Secure and Trustworthy Machine Learning — Reykjavik, Iceland, Early May 2027">
</div>

----

## Overview

WICE 2027 aims to advance the study of incentives and contribution evaluation in collaborative machine learning. As federated learning moves beyond training a single shared model toward multi-agent systems, and as data valuation, incentive compatibility, and privacy-preserving computation become central to any large-scale collaboration, quantifying each participant's contribution — fairly, robustly, and without exposing private data — has never been more critical.

This workshop explores contribution evaluation metrics and their axiomatic foundations, the robustness of contribution scores against manipulation and poisoning, incentive mechanisms and mechanism design for collaborative learning, and credit assignment in multi-agent and LLM-agent collaboration, addressing key challenges including compatibility with privacy-enhancing technologies, system and statistical heterogeneity, and verifiable reward distribution. By bringing together researchers and practitioners from the federated learning, security and privacy, data valuation, and game theory communities, WICE fosters discussion on the incentive foundations that determine whether collaborative learning is worth participating in for those involved — co-located with IEEE SaTML 2027 in Reykjavík, Iceland, on May 3, 2027.

---

## Call for Papers

We invite short papers of up to **6 pages excluding references**, in the double-column IEEE conference format, submitted in a single track. Suitable submissions include novel preliminary results, systematization and position papers, and condensed versions of mature, unpublished work.

### Topics of interest include, but are not limited to:

- Contribution evaluation metrics, axiomatic foundations, and scalable approximations (e.g., Shapley-based measures)
- Contribution evaluation under privacy-enhancing technologies (secure aggregation, differential privacy, trusted hardware)
- Robustness of contribution scores: manipulation, gaming, poisoning, and defenses
- Incentive mechanisms, payments, model-based rewards, and mechanism design for collaborative learning
- Free-riding, misbehavior detection, and accountability
- Fairness of reward and contribution allocation
- Data valuation, data and model marketplaces, and pricing of data and privacy
- Game-theoretic models of participation, coalition formation, and interdependent privacy
- Contribution evaluation under system and statistical heterogeneity: non-IID data, stragglers, intermittent availability, and partial participation
- Cost-aware incentives for the computation, communication, and energy expended by participants, particularly in cross-device, edge, and IoT federations
- Contribution- and incentive-aware client selection, personalization, and federated unlearning
- Verifiable and auditable reward distribution, including blockchain- and smart-contract-based incentive mechanisms
- Contribution evaluation and incentives for collaborative fine-tuning of foundation models and large language models
- Credit assignment, incentives, and contribution evaluation in multi-agent (including LLM-agent) collaboration
- Deployment experiences, benchmarks, and case studies from real-world cross-silo and cross-device federations

👉 [Read the full call for papers details](https://bmeedu-my.sharepoint.com/personal/pejo_balazs_vik_bme_hu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fpejo%5Fbalazs%5Fvik%5Fbme%5Fhu%2FDocuments%2FUNIVERSITY%2F5%20Adjunct%20%2823%2D26%29%2FEvents%2FWICE%2FWICE2027%2DCFP%2Epdf&parent=%2Fpersonal%2Fpejo%5Fbalazs%5Fvik%5Fbme%5Fhu%2FDocuments%2FUNIVERSITY%2F5%20Adjunct%20%2823%2D26%29%2FEvents%2FWICE&share=cQoD0kwlPg%5FcRpK3mSj0iM%5FuEgUCastobZcpJTOUzTA2B8kbBA&CID=77a08d01%2D7ed6%2D4d13%2D9915%2D15494e05d263)

### Review process

Reviewing is double-blind; each paper will receive at least two reviews.

### Publication

Accepted papers will be presented at the workshop and published in the **workshop proceedings alongside the IEEE SaTML 2027 conference proceedings**. In addition, **authors of all submissions will be invited to submit extended versions to an associated journal special issue, subject to the journal's independent peer review. More info at the bottom of this page.**

**At least one author of each accepted paper must complete a Full registration by the camera-ready deadline and present the paper in person at the workshop**

## Submission Site

Papers must be submitted through OpenReview:

[https://openreview.net/group?id=IEEE.org/SaTML/2027/Workshop/WICE](https://openreview.net/group?id=IEEE.org/SaTML/2027/Workshop/WICE)

**OpenReview's moderation policy for newly created profiles:**

- New profiles created **without** an institutional email will go through a moderation process.
- New profiles created **with** an institutional email will be activated automatically.

We encourage authors to create or update their OpenReview profiles well before the submission deadline (January 03, 2027).

### Policies

Submissions must be original and not published or under review elsewhere; the workshop follows the IEEE Code of Conduct

### Important Dates

All deadlines are 11:59 PM AoE (Anywhere on Earth).

| Milestone | Date |
|---|---|
| Paper submission | January 03, 2027 |
| Acceptance notification | January 31, 2027 |
| Camera-ready (for proceedings) | March 19, 2027 |
| **Workshop** | **May 3, 2027** |

---

## Organizers

<div class="organizers-grid">
  <div class="organizer" id="organizer-pejo">
    <img src="{{ '/assets/images/organizers/balazs-pejo.jpg' | relative_url }}" alt="Balázs Pejó" class="organizer-photo">
    <p class="organizer-name"><a href="https://www.crysys.hu/~pejo/">Balázs Pejó</a></p>
    <p class="organizer-affiliation">Budapest University of Technology and Economics, Hungary</p>
  </div>
  <div class="organizer" id="organizer-drew">
    <img src="{{ '/assets/images/organizers/steve-drew.jpg' | relative_url }}" alt="Steve Drew" class="organizer-photo">
    <p class="organizer-name"><a href="https://profiles.ucalgary.ca/steve-drew">Steve Drew</a></p>
    <p class="organizer-affiliation">University of Calgary, Canada</p>
  </div>
  <div class="organizer" id="organizer-tang">
    <img src="{{ '/assets/images/organizers/qiang-tang.jpg' | relative_url }}" alt="Qiang Tang" class="organizer-photo">
    <p class="organizer-name"><a href="https://researchportal.list.lu/scientific-community/detail/tang-qiang">Qiang Tang</a></p>
    <p class="organizer-affiliation">Luxembourg Institute of Science and Technology, Luxembourg</p>
  </div>
  <div class="organizer" id="organizer-jaramillo">
    <img src="{{ '/assets/images/organizers/delio-jaramillo-velez.jpg' | relative_url }}" alt="Delio Jaramillo-Velez" class="organizer-photo">
    <p class="organizer-name"><a href="https://sites.google.com/view/delio-jaramillo-velez/home">Delio Jaramillo-Velez</a></p>
    <p class="organizer-affiliation">University of La Laguna, Spain</p>
  </div>
</div>

### Program Committee

<div class="organizers-grid">
<div class="organizer" id="pc-Ács">
    <img src="{{ '/assets/images/program-committee/acs.jpg' | relative_url }}" alt="Gergely Ács" class="organizer-photo">
    <p class="organizer-name"><a href="https://www.crysys.hu/~acs/">Gergely Ács</a></p>
    <p class="organizer-affiliation">Budapest University of Technology and Economics, Hungary</p>
  </div>
  <div class="organizer" id="pc-biczok">
    <img src="{{ '/assets/images/program-committee/biczok.jpg' | relative_url }}" alt="Gergely Biczók" class="organizer-photo">
    <p class="organizer-name"><a href="https://www.crysys.hu/member/biczok">Gergely Biczók</a></p>
    <p class="organizer-affiliation">Budapest University of Technology and Economics, Hungary</p>
  </div>
   <div class="organizer" id="pc-Guo">
    <img src="{{ '/assets/images/program-committee/guo.jpg' | relative_url }}" alt="Yuejun Guo" class="organizer-photo">
    <p class="organizer-name"><a href="https://researchportal.list.lu/scientific-community/detail/guo-yuejun">Yuejun Guo</a></p>
    <p class="organizer-affiliation">Luxembourg Institute of Science and Technology, Luxembourg</p>
  </div>
  <div class="organizer" id="pc-wzmeng">
    <img src="{{ '/assets/images/program-committee/wzmeng.jpg' | relative_url }}" alt="Weizhi Meng" class="organizer-photo">
    <p class="organizer-name"><a href="https://wzmeng.github.io/homepage/">Weizhi Meng</a></p>
    <p class="organizer-affiliation">Lancaster University, United Kingdom</p>
  </div>
  <div class="organizer" id="pc-zhu">
    <img src="{{ '/assets/images/program-committee/zhu.jpg' | relative_url }}" alt="Zhuangdi Zhu" class="organizer-photo">
    <p class="organizer-name"><a href="https://zhuangdizhu.github.io">Zhuangdi Zhu</a></p>
    <p class="organizer-affiliation">George Mason University, USA</p>
  </div>
   <div class="organizer" id="pc-amir">
    <img src="{{ '/assets/images/program-committee/amir.jpg' | relative_url }}" alt="Amir Houmansadr" class="organizer-photo">
    <p class="organizer-name"><a href="https://people.cs.umass.edu/~amir/index.html">Amir Houmansadr</a></p>
    <p class="organizer-affiliation">University of Massachusetts Amherst, USA</p>
  </div>
</div>

<!--Gergely Biczók — Budapest University of Technology and Economics, Hungary
Gergely Ács — Budapest University of Technology and Economics, Hungary
Yuejun Guo — Luxembourg Institute of Science and Technology, Luxembourg
<li>Zhuangdi Zhu — George Mason University, USA</li>
  <li>Yuejun Guo — Luxembourg Institute of Science and Technology, Luxembourg</li>
  <li>Camilla Hollanti — Aalto University, Finland</li>
  <li>Jianhong Wang — University of Bristol, UK</li>
</ul>-->

### Contact

pejo@crysys.hu

---

## Program

TBA

### Keynotes

<div class="keynotes-list">
  <div class="keynote" id="keynote-houmansadr">
    <img src="{{ '/assets/images/keynotes/amir.jpg' | relative_url }}" alt="Amir Houmansadr" class="organizer-photo">
    <div>
      <p class="organizer-name"><a href="https://people.cs.umass.edu/~amir/">Amir Houmansadr</a></p>
      <p class="organizer-affiliation">University of Massachusetts Amherst, USA</p>
      <p class="keynote-bio">Amir Houmansadr is a Full Professor of Computer Science at the University of Massachusetts Amherst, where he has been on the faculty since 2014. He received his Ph.D. from the University of Illinois at Urbana-Champaign in 2012 and was then a postdoctoral scholar at the University of Texas at Austin. His research focuses on network and AI security and privacy, with an emphasis on privacy-enhancing technologies and trustworthy AI. His work ranges from designing and deploying censorship circumvention systems and analyzing messaging platforms and machine-learning APIs for privacy leakage, to deriving privacy bounds with game theory and information theory and evaluating the security and privacy of emerging AI technologies. He leads the <a href="https://people.cs.umass.edu/~amir/Research.html">Secure, Private Internet (SPIN) Research Group</a> and co-leads the <a href="https://aisec.cs.umass.edu/">UMass AI Security Lab</a>.</p>
    </div>
  </div>
</div>

### Accepted papers

TBA

---

## Journal Special Issue

WICE partners with **Frontiers in Computer Science** (Computer Security section) on a companion Research Topic, [*Incentives and Contribution Evaluation in Secure Collaborative Learning*](https://www.frontiersin.org/research-topics/85885/incentives-and-contribution-evaluation-in-secure-collaborative-learning), edited by the workshop co-chairs: Balázs Pejó, Steve Drew, Qiang Tang, and Delio Jaramillo-Velez.

The Research Topic treats contribution evaluation as both a security mechanism and an attack surface in federated learning. It welcomes original research, systematization-of-knowledge, survey, and perspective articles on topics such as attacks on and defenses for contribution scoring, privacy-preserving and Byzantine-robust evaluation, secure and verifiable reward distribution, mechanism design, data valuation, and credit assignment in multi-agent and LLM-agent collaboration.

**Authors and attendees of WICE are warmly invited to submit substantially extended versions**, and the Research Topic is also open to original submissions from outside the workshop.

👉 [Read the full call and submit at the Research Topic page](https://www.frontiersin.org/research-topics/85885/incentives-and-contribution-evaluation-in-secure-collaborative-learning)
