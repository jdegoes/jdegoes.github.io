---
layout: page
permalink: /videos/
title: Videos
description: Technical talks, workshops, interviews, livestreams, and The Ultimate Coder featuring John A. De Goes.
tags: [videos, talks, conferences, workshops, programming]
image:
  feature: colorado-sunset-3.jpg
---

Technical talks, workshops, interviews, livestreams, and **The Ultimate Coder**. Newest YouTube uploads first.

{% assign videos = site.data.videos | sort: 'date' | reverse %}
{% assign years = videos | group_by_exp: 'video', "video.date | date: '%Y'" %}
<nav aria-label="Video years">
  <p>{% for year in years %}<a href="#videos-{{ year.name }}">{{ year.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
</nav>
{% for year in years %}
<section aria-labelledby="videos-{{ year.name }}">
  <h2 id="videos-{{ year.name }}">{{ year.name }}</h2>
  <ul>
    {% for video in year.items %}
    <li>
      <a href="https://www.youtube.com/watch?v={{ video.id }}">{{ video.title | escape }}</a><br>
      <small><time datetime="{{ video.date }}">{{ video.date | date: '%B %-d, %Y' }}</time> · {{ video.channel | escape }}</small>
    </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
