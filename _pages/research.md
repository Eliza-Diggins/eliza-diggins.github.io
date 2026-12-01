---
permalink: /research/
title: "Research"
excerpt: "Research by Eliza Diggins on astrophysical transients—LFBOTs, fast radio bursts, supernovae, and tidal disruption events—including the Trilobite modeling code and the UVEX mission, and X-ray astrophysics of galaxy clusters."
author_profile: true
redirect_from:
  - /research.html
customjs:
  - "/assets/js/accordian.js"
---

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">

I am currently a graduate fellow in astrophysics at the [University of California, Berkeley](https://www.berkeley.edu),
where I work in the [Transients, Extragalactic group (TREX)](https://github.com/TransientsExtragalactic) studying the most extreme explosions in the universe.
This includes supernovae, gamma ray bursts (GRBs), tidal disruption events (TDEs), fast radio bursts (FRBs), and other transient phenomena.
My research focuses on bridging theory and observation to model and understand these transients, their host environments, and their emission mechanisms.
Before this, I held research roles at the [University of Utah](https://www.physics.utah.edu/) in both astrophysics and
biomedical data science.

My present research focuses on theory, modeling, and observation of various classes of astrophysical transients. In particular,
I am currently interested in some of the following topics:

- The nature of luminous fast blue optical transients (LFBOTs) and their progenitors.
- Methods for improving the study of transients in the radio band, particularly synchrotron modeling beyond the
  standard equipartition assumption.
- The role of binary interactions in shaping the circumstellar environments of massive stars and their subsequent
  explosive deaths.
- The use of machine learning and data-driven approaches to classify and analyze transient events in large-scale surveys.
- The source of FRB dispersion measures and their use in cosmological inference.

### Theory and Modeling: Trilobite

Much of my theoretical work in TREX is built into [**Trilobite**](https://transientsextragalactic.github.io/Trilobite/dev/index.html),
an open-source Python ecosystem for rapid-deployment modeling of astrophysical transients that I develop and maintain
together with the group. Trilobite provides modular physics components (dynamics, radiation, opacity, and more)
that can be assembled into custom transient models, along with inference tools for fitting those models to
observations and constraining their physical parameters. It is designed to make detailed, physically motivated modeling of
shock-powered emission from GRBs, TDEs, supernovae, LFBOTs, and other transients fast enough to be used routinely
rather than as a one-off exercise. The [source code](https://github.com/TransientsExtragalactic/Trilobite) is available on GitHub.

### Fast Radio Bursts

A number of repeating FRBs show dispersion-measure excesses far larger than their host galaxies' diffuse gas can
explain, and they are found preferentially in low-metallicity dwarf galaxies. In collaboration with
Calvin Leung and Wenbin Lu, I have investigated whether the H II regions surrounding young, massive stellar
associations can account for both observations. Using a semianalytic model together with radiation-hydrodynamic
simulations, we showed that dust absorption of ionizing photons makes extreme dispersion measures most likely in
young, dust-poor, low-metallicity environments. This result also suggests a route toward cleaner FRB samples for
using dispersion measures to probe the intergalactic medium. See the paper,
[*High Dispersion-measure Fast Radio Bursts from Young, Dust-poor H II Regions*](https://iopscience.iop.org/article/10.3847/2041-8213/aebeca)
(Diggins, Leung & Lu 2026, ApJL), and my [associated talk](/talks/2026-10-01-Berkeley-AstroLunch).

### UVEX

I am a member of the science team for the [Ultraviolet Explorer (UVEX)](https://www.uvex.caltech.edu/page/science-team),
a NASA mission led by Caltech that will carry out deep, all-sky surveys in the ultraviolet and open up the
time-domain UV sky. Within the team, I lead survey simulation and transient injection studies: end-to-end simulations
that inject populations of kilonovae, TDEs, LFBOTs, supernovae, and other transients into realistic UVEX survey
schedules to forecast what the mission will detect and how best to design and use its surveys. This work is carried
out in the open-source [`uvex-transients`](https://github.com/TransientsExtragalactic/uvex-transients) package.

## X-Ray Astrophysics

As an undergraduate (and externally as a graduate student), I have been a member of the 
[X-Ray Astrophysics Group at the University of Utah](https://www.astro.utah.edu/~wik/),
working under Dr. Daniel Wik. The group focuses on the X-ray emission of galaxy clusters
and active galactic nuclei (AGN), and how these observations can be used to constrain
various astrophysical processes. As part of my work in the group, I have

- worked with the [EROSITA all-sky survey](https://erosita.mpe.mpg.de/dr1/) team to 
  identify anomalous hard-band X-ray sources.
- Contributed to work on the cross-calibration of X-ray observatories, including
  [Chandra](https://chandra.harvard.edu/),
  [XMM-Newton](https://www.cosmos.esa.int/web/xmm-newton),
  [NuSTAR](https://nustar.caltech.edu/),
  and [XRISM](https://xrism.isas.jaxa.jp/en/). My work explores the use of deep-learning
  and simulation-based (likelihood-free) inference to identify calibration 
  systematics between these observatories.
- Worked on our understanding / interpretation of results from [XRISM's](https://xrism.isas.jaxa.jp/en/)
  RESOLVE instrument, a high-resolution X-ray microcalorimeter. This instrument's small field of view
  and high spectral resolution make it ideal for probing the microphysics of the intracluster medium,
  particularly in the context of turbulence; however, its small field of view also makes it
  challenging to interpret. I have worked on theoretical models of XRISM observations of galaxy clusters
  to help inform observing strategies and data analysis.

## Data Science

My work in epidemiology has focused on modeling the dynamics of rare diseases and understanding
the intersection between infectious diseases and autoimmune conditions. I leverage advanced
statistical analysis,
machine learning, and big data techniques to uncover insights from large-scale patient datasets.

As the lead data scientist in the Weller Lab at the University of Utah School of Dentistry,
I managed patient datasets that were 10 to 100 times larger than those typically seen in the
literature. This positioned our work at the forefront of rare disease research,
enhancing both the quality and statistical rigor of our findings. The recent
emergence of massive-scale electronic health record (EHR) datasets has provided a
novel tool in precision epidemiology research which we have harnessed to understand
the dynamics of even extremely rare disease phenotypes.

My role involved not only technical development but also cross-disciplinary collaboration.
I have applied my computational skills to open new avenues of research within the lab,
bridging gaps between disciplines and pushing the boundaries of what’s possible
in understanding autoimmune disease mechanisms. This has led to impactful research
that has been presented at both national and international conferences.

---

# Publications

<div class="publications-intro">
  <p style="font-size: 1.15em; margin-bottom: 0.8em;">
    Over the past few years, I’ve worked on projects spanning computational astrophysics,
    biomedical data science, and inclusive pedagogy. Below is a selection of my publications,
    including peer-reviewed journal articles, collaborative research, and conference abstracts.
  </p>
  <p>
  I might be a little bit slow to update this page directly, so for a fully up-to-date list of my publications,
  please check the google scholar profile linked below.
  </p>
  {% if site.author.googlescholar %}
    <p class="wordwrap">
      For a full list, see <a href="{{ site.author.googlescholar }}" target="_blank">my Google Scholar profile →</a>
    </p>
  {% endif %}
</div>

{% include base_path %}

<div class="publications-list">
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
</div>


<style>
  .publications-intro {
    background: #f9f9fb;
    border-left: 5px solid #0066cc;
    padding: 18px 24px;
    border-radius: 10px;
    margin-bottom: 30px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  }
  .wordwrap a {
    font-weight: bold;
    color: #0066cc;
    text-decoration: none;
  }
</style>
