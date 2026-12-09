---
title: "Teaching"
permalink: /courses/
redirect_from:
  - /teach/
  - /teaching/
---

<style>
.course-figs { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5em; margin: 1em 0 1.5em 0; }
.course-fig svg { display: block; width: 100%; height: auto; }
.course-fig__caption { margin-top: 0.1em; font-size: 0.75em; text-align: center; color: var(--global-fig-caption-color); }
@media (max-width: 700px) { .course-figs { grid-template-columns: 1fr; } }
.teach-entry { display: grid; grid-template-columns: 1fr auto; gap: 1em; margin-bottom: 1em; line-height: 1.45; }
.teach-entry:last-child { margin-bottom: 0; }
.teach-title { font-weight: 600; text-align: left; }
.teach-title em { font-weight: normal; opacity: 0.75; }
.teach-meta { font-size: 0.88em; opacity: 0.85; }
.teach-score { font-size: 0.8em; font-variant-numeric: tabular-nums; opacity: 0.7; white-space: nowrap; padding-top: 0.2em; }
</style>

I teach quantitative methods and research design to social science students (full-semester courses, condensed research trainings, summer schools, and workshops) at Goethe University Frankfurt, the University of Cologne, and elsewhere, with a mean student evaluation of 1.5 (1.0 being the best score).

Below is a selection of courses with materials in open access. For a collection of my teaching repositories, please visit [Czymara Courses](https://github.com/czymaracourses).

## Open-access Full Courses and Research Trainings

### Computational Social Science

This full-semester course provides an introduction to computational social science and equips students with the skills to analyze large datasets, apply machine learning models, and use natural language processing for text analysis. It covers the full pipeline of computational data analysis, from data collection and preprocessing to data analysis and interpretation - all based on publicly available data. The course materials are openly accessible in this [GitHub repository](https://github.com/czymaracourses/CSS).

### Longitudinal Data Analysis

I am regularly teaching on the analysis of longitudinal data in R, including a full semester [research training](https://github.com/czymaracourses/LongDataAnalysis) or a condensed two-day [summer school course](https://github.com/czymaracourses/PanelReg) (*note:* the materials are currently offline). Both formats include lectures and practical tutorials. This course introduces the essential tools for analyzing panel data in the social sciences to assess trends over time and explore causal relationships. Participants learn to manage panel data workflows in R, covering data sourcing, preparation, and analysis techniques.

### Multilevel Modelling

My comprehensive research training [Comparative Social Research with Multi-level Modelling in R](https://github.com/czymaracourses/CompSocResearch) is fully available in open access. The curriculum is structured around data from the [European Social Survey](https://www.europeansocialsurvey.org/), with 15 sessions, each including a 90-minute lecture and a 90-minute tutorial, providing a balance of theoretical grounding and practical application. This course offers a thorough, hands-on approach to comparative social research, covering both introductory and advanced multilevel modeling.

The materials for the course are also available in Stata. Write me an email if you are interested.

## Open-access Short Courses

### Introductions to R and Python

If you're interested in mastering the basics of R and Python, I've created interactive Colabs to help you build an intuitive understanding of [R](https://colab.research.google.com/github/czymaracourses/intros/blob/main/Intro_to_R.ipynb)'s core logic and essential functions, along with their [Python](https://colab.research.google.com/github/czymaracourses/intros/blob/main/Intro_to_Python.ipynb) equivalents.

### Topic Modelling

My workshop [Topic Modelling in R and Python](https://sites.google.com/view/dariia-mykhailyshyna/main/r-workshops-for-ukraine#h.k2gh03lf4lre), part of the [Workshops for Ukraine](https://sites.google.com/view/dariia-mykhailyshyna/main/r-workshops-for-ukraine) series, is freely accessible. You can find the workshop slides [here](https://czymaracourses.github.io/TopicModelling/topic_models_Ukraine_23.html#/title-slide). For a hands-on experience, explore the interactive Colab notebooks: the first Colab focuses on [R implementations](https://colab.research.google.com/github/czymaracourses/TopicModelling/blob/main/topic_models_R.ipynb), the second covers [Python applications](https://colab.research.google.com/github/czymaracourses/TopicModelling/blob/main/topic_models_BERTopic.ipynb). These materials provide practical guidance for applying topic modeling techniques in both R and Python, using real newspaper texts as examples.

## Courses Taught

*Student evaluations on the right; 1.0 is the best possible score. Goethe University Frankfurt used a 1–6 scale, the University of Cologne a 1–5 scale.*

<div class="course-figs">
  <div class="course-fig" role="img" aria-label="Teaching evaluation scores over time">
{% include teaching/evalovertime.svg %}
  </div>
  <div class="course-fig" role="img" aria-label="Word cloud of student evaluations">
{% include teaching/wordcloud_en.svg %}
  <div class="course-fig__caption">Student evaluations of my courses (translated)</div>
  </div>
</div>

<div class="timeline">
  <div class="timeline__group">
    <div class="timeline__year">2026</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Migration, Families and Households</div><div class="teach-meta">University of Groningen<span class="timeline__date">Nov</span><span class="timeline__tag">Guest lecture · MA Population Studies</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">Introduction to Migration &amp; Migrants Research</div><div class="teach-meta">NIDI<span class="timeline__date">Apr</span><span class="timeline__tag">PhD course</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">Migration, Families and Households</div><div class="teach-meta">University of Groningen<span class="timeline__date">Jan</span><span class="timeline__tag">Guest lecture · MA Population Studies</span></div></div><div class="teach-score"></div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2025</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Von Nationen und Narrativen: Identitäten in multiethnischen Gesellschaften <em>(Of Nations and Narratives: Identities in Multi-ethnic Societies)</em></div><div class="teach-meta">Johannes Gutenberg University Mainz<span class="timeline__date">Jun</span><span class="timeline__tag">Ringvorlesung</span></div></div><div class="teach-score"></div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2024</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Computational Social Science</div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Winter 2024/25</span></div></div><div class="teach-score">1.2 / 6</div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2023</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Introduction to Topic Modelling in R and Python</div><div class="teach-meta">Workshops for Ukraine (online)<span class="timeline__date">Oct</span><span class="timeline__tag">Workshop</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">Einführung in die Panelregression <em>(Introduction to Panel Regression)</em></div><div class="teach-meta">DeZIM Summer School<span class="timeline__date">Aug</span><span class="timeline__tag">Summer school</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">Computational Social Science of Democratic Debate: Topic Models</div><div class="teach-meta">BIGSSS Summer School, Constructor University<span class="timeline__date">Jul</span><span class="timeline__tag">Summer school</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">IGS3 Excellence group</div><div class="teach-meta">Tel Aviv University<span class="timeline__date">Jan</span><span class="timeline__tag">Guest lecture</span></div></div><div class="teach-score"></div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2022</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Längsschnittdatenanalyse in R <em>(Longitudinal Data Analysis in R)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Summer 2022</span></div></div><div class="teach-score">1.5 / 6</div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2021</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Vergleichende Sozialforschung mit Mehrebenenmodellen in R <em>(Comparative Social Research with Multilevel Models in R)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Winter 2021/22</span></div></div><div class="teach-score">1.8 / 6</div></div>
      <div class="teach-entry"><div><div class="teach-title">Multilevel Analysis</div><div class="teach-meta">Frankfurt Digital Summer School<span class="timeline__date">Aug</span><span class="timeline__tag">Summer school</span></div></div><div class="teach-score"></div></div>
      <div class="teach-entry"><div><div class="teach-title">Längsschnittdatenanalyse und Kausalität <em>(Longitudinal Data Analysis and Causality)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Summer 2021</span></div></div><div class="teach-score">1.2 / 6</div></div>
      <div class="teach-entry"><div><div class="teach-title">Politische Soziologie I <em>(Political Sociology I)</em></div><div class="teach-meta">University of Bamberg (online)<span class="timeline__date">Jun</span><span class="timeline__tag">Guest lecture</span></div></div><div class="teach-score"></div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2020</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Längsschnittdatenanalyse und Kausalität <em>(Longitudinal Data Analysis and Causality)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Winter 2020/21</span></div></div><div class="teach-score">1.2 / 6</div></div>
      <div class="teach-entry"><div><div class="teach-title">Längsschnittdatenanalyse und Kausalität <em>(Longitudinal Data Analysis and Causality)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Summer 2020</span></div></div><div class="teach-score">1.4 / 6</div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2019</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Vergleichende Sozialforschung mit Mehrebenenmodellen <em>(Comparative Social Research with Multilevel Models)</em></div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Winter 2019/20</span></div></div><div class="teach-score">1.5 / 6</div></div>
      <div class="teach-entry"><div><div class="teach-title">Analyzing longitudinal data and the issue of causality</div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Summer 2019</span></div></div><div class="teach-score">1.4 / 6</div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2018</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Quantitative comparative social research with multi-level modeling</div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Winter 2018/19</span></div></div><div class="teach-score">1.6 / 6</div></div>
      <div class="teach-entry"><div><div class="teach-title">An applied introduction into quantitative comparative social research</div><div class="teach-meta">Goethe University Frankfurt<span class="timeline__date">Summer 2018</span></div></div><div class="teach-score">1.7 / 5</div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2017</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Analysis of cross-sectional data</div><div class="teach-meta">University of Cologne<span class="timeline__date">Winter 2017/18</span><span class="timeline__tag">Tutor</span></div></div><div class="teach-score">1.4 / 5</div></div>
      <div class="teach-entry"><div><div class="teach-title">Analysis of longitudinal data</div><div class="teach-meta">University of Cologne<span class="timeline__date">Summer 2017</span><span class="timeline__tag">Tutor</span></div></div><div class="teach-score"></div></div>
    </div>
  </div>
  <div class="timeline__group">
    <div class="timeline__year">2016</div>
    <div class="timeline__items">
      <div class="teach-entry"><div><div class="teach-title">Analysis of cross-sectional data</div><div class="teach-meta">University of Cologne<span class="timeline__date">Winter 2016/17</span><span class="timeline__tag">Tutor</span></div></div><div class="teach-score">1.6 / 5</div></div>
      <div class="teach-entry"><div><div class="teach-title">Analysis of longitudinal data</div><div class="teach-meta">University of Cologne<span class="timeline__date">Summer 2016</span><span class="timeline__tag">Tutor</span></div></div><div class="teach-score">2.0 / 5</div></div>
    </div>
  </div>

</div>
