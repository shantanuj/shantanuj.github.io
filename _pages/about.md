---
permalink: /
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<h2 style="margin-top:0;"> About me </h2>
Hello! I am a research engineer at A*STAR Singapore's [Social and Cognitive Computing Department](https://www.a-star.edu.sg/ihpc/ihpc-research-capabilities/social-cognitive-computing) working in the direction of cognitively-based AI. 

I specifically work on:
1. Developing a **commonsense knowledge resource** for machine reading applications (advised by [Kenneth Kwok](https://www.researchgate.net/profile/Kenneth-Kwok-2) and [Erik Cambria](https://dr.ntu.edu.sg/cris/rp/rp00927)).
2. **Functionally integrating relevant cognitive phenomena** to build more effective computer vision models for scene understanding tasks (advised by [Basura Fernando](https://basurafernando.github.io/) and [Cheston Tan](https://scholar.google.com/citations?user=Up0UYEYAAAAJ)).

A common theme of my research is to -- (i) identify cognitive capabilities/functionalities relevant to more effective AI, (ii) integrate the capabilities through new computational operations or learning resources, and (iii) demonstrate benefit of integrated capabilities on relevant tasks, benchmarks or applications. 
The broad motive is to contribute towards a blueprint for building **more intelligent and reliable AI** that is informed by cognitive science and complementary to machine learning developments. 

My CV is available [here](/cv/).

<h2 style="clear: both;" id="papers">Selected Papers </h2>
<p>Please see <a href="https://scholar.google.com/citations?user=GmGNq2MAAAAJ&hl=en">my Google Scholar profile</a> for a complete list.</p>
{% for publication in site.data.publications.papers%}
  {% include publication-single.html %}
{% endfor %}







