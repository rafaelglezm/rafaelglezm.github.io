---
permalink: /
title: "Cardiologist and physician-scientist"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a consultant cardiologist and physician-scientist at the Heart Failure and Transplant Unit of **Hospital Universitario Reina Sofía** (Córdoba, Spain). My research sits at the interface between clinical cardiology and trial methodology, and is supported by a competitive **Juan Rodés contract**, funded by the Instituto de Salud Carlos III (ISCIII, Spain's national health research funding agency) and co-funded by the European Union.

I am an Emerging Investigator at the **Maimónides Biomedical Research Institute of Córdoba (IMIBIC)**, an affiliated investigator of the **CIBERCV** network, and a visiting investigator at the **Centro Nacional de Investigaciones Cardiovasculares (CNIC)** through the European COMPASS project.

Research focus
======
I conduct clinical and methodological research, always with the aim of improving patient-centred outcomes. My main areas of interest are the most prevalent cardiovascular conditions, particularly **heart failure** and **ischaemic heart disease**, together with **cardio-oncology** and the study of vulnerable populations exposed to the cardiotoxic effects of cancer therapies. More recently I have developed a line of **clinical-trial methodology**, including the use of healthcare-systems data to design more efficient trials and the application of estimands such as the win ratio to composite endpoints. Within this line, I am **principal investigator** of a multicentre project on the relevance of cardiovascular endpoints from the patient's perspective and its impact on the design and analysis of clinical trials, **funded by the ISCIII (PI26/00816, 2027-2030)** and by the Spanish and Andalusian Societies of Cardiology.

Training
======
I hold a **PhD in Biomedicine** from the Universidad de Córdoba (2022) and an **MSc in Statistics for Clinical Trials** from **University College London (UCL)**, awarded with Distinction. My UCL research project, carried out during an ISCIII-funded mobility stay at the **MRC Clinical Trials Unit at UCL**, validated a computational algorithm for the identification of myocardial infarction in healthcare-systems data. I maintain an active methodological collaboration with the unit.

Service and teaching
======
I serve as **Statistical Editor** of *JACC: Advances* and I am a board member of the **Heart Failure Association of the Spanish Society of Cardiology (SEC)**. Alongside my clinical and research activity, I supervise doctoral theses and undergraduate dissertations and teach within the Degree in Medicine at the Universidad de Córdoba. Details are on the [Teaching](/teaching/) and [CV](/cv/) pages.

Selected publications
======
I am author or co-author of more than 85 peer-reviewed publications, several of them as principal (first or corresponding) author and a number in top-decile (D1) journals. A selection follows, and the full list is on the [Publications](/publications/) page.

{% include base_path %}
<ul>
{%- for post in site.publications reversed -%}
  {%- if post.featured -%}
  <li><a href="{% if post.paperurl %}{{ post.paperurl }}{% else %}{{ base_path }}{{ post.url }}{% endif %}"><strong>{{ post.title }}</strong></a><br /><i>{{ post.venue }}</i>, {{ post.date | date: "%Y" }}{% if post.featured_note %}. {{ post.featured_note }}{% endif %}</li>
  {%- endif -%}
{%- endfor -%}
</ul>

Contact
======
Academic correspondence: [rafael.gonzalez@imibic.org](mailto:rafael.gonzalez@imibic.org). ORCID: [0000-0001-8446-7369](https://orcid.org/0000-0001-8446-7369).
