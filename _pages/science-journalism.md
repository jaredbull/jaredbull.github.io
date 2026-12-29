---
layout: single
title: "Science Journalism"
permalink: /science-journalism/
author_profile: true
---

# Science Journalism

I believe that in addition to research output, the ability to effectively communicate science to the general public is an important skill to have as a scientist. To strengthen this skill, I write for [Astrobites](https://astrobites.org), a graduate-student-run site that summarizes recent astronomy research for undergraduates. I also find this to be a satisfying medium for sharing science that I find interesting to a wider audience. Here are some of my articles:

{% assign bites = site.data.astrobites | sort: "date" | reverse %}
{% for bite in bites %}
<div class="bite">
  <div class="bite-img">
    <a href="{{ bite.url }}"><img src="{{ site.baseurl }}{{ bite.image }}" alt="{{ bite.title }}"></a>
  </div>
  <div class="bite-text">
    <h3><a href="{{ bite.url }}">{{ bite.title }}</a></h3>
    <p class="bite-meta">{{ bite.date | date: "%B %-d, %Y" }}
  </div>
</div>
{% endfor %}
