---
layout: default
title: 스터디 기록
---

<section class="study-hero">
  <p>국민대학교 모각공 · 팀 이정남</p>
  <h1>함께 읽고, 직접 구현한 딥러닝</h1>
  <p>퍼셉트론부터 생성 모델과 CLIP까지, 2026년 2학기 스터디 기록입니다.</p>
  <a href="{{ '/about/' | relative_url }}">팀과 학습 범위 보기 →</a>
</section>

<h2>회차별 기록</h2>
<ol class="study-archive">
{% assign sessions = site.posts | reverse %}
{% for post in sessions %}
  <li>
    <a href="{{ post.url | relative_url }}">
      <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: '%m.%d' }}</time>
      <span>{{ post.title | escape }}</span>
    </a>
  </li>
{% endfor %}
</ol>
