---
title: Research
# layout: splash
author_profile: true
permalink: /research/
toc: true
toc_sticky: yes
search: exclude
sitemap: false
---


## Publications

<p class="text-small"><i>Nota Bene: Authors are usually listed alphabetically, often even arbitrarily, among mathematicians and theoretical computer scientists. See <a href="http://www.ams.org/profession/leaders/CultureStatement04.pdf">this statement</a> from the American Mathematical Society for details.</i></p>

<!--
Note for myself
publication_list.html is under _includes
publications.yml is under _data
colleagues.yml is also under _data
-->

{%- comment -%}
  Topic filter. Topics come from the `topics:` list on each paper in publications.yml,
  in the order they first appear. The buttons stay hidden without JavaScript.
{%- endcomment -%}
{% assign all_papers = site.data.publications %}
{% assign topic_names = "" | split: "" %}
{% for paper in all_papers %}{% for t in paper.topics %}{% unless topic_names contains t %}{% assign topic_names = topic_names | push: t %}{% endunless %}{% endfor %}{% endfor %}
{%- comment -%}
  Button rows: "All work" on its own row, then the topics listed in `main_topics` (in this order),
  then every other topic (in order of first appearance, including any new topic you add later), with "STEM education" always last.
{%- endcomment -%}
{% assign main_topics = "Leakage-resilient cryptography|Computer security|Additive combinatorics" | split: "|" %}
{% assign other_topics = "" | split: "" %}
{% for t in topic_names %}{% unless main_topics contains t or t == "STEM education" %}{% assign other_topics = other_topics | push: t %}{% endunless %}{% endfor %}
{% if topic_names contains "STEM education" %}{% assign other_topics = other_topics | push: "STEM education" %}{% endif %}
<div class="tag-filter pub-filter" role="group" aria-label="Filter papers by topic" hidden>
  <div class="pub-filter__row">
    <button type="button" class="link-pill is-active" data-topic="" aria-pressed="true">All work (sorted chronologically) <span class="tag-filter__count">{{ all_papers | size }}</span></button>
  </div>
  {%- assign topic_rows = "" | split: "" | push: main_topics | push: other_topics -%}
  {%- for row in topic_rows -%}
  {%- if row.size > 0 %}
  <div class="pub-filter__row">
    {%- for t in row -%}
      {%- assign c = 0 -%}
      {%- for paper in all_papers -%}{%- if paper.topics contains t -%}{%- assign c = c | plus: 1 -%}{%- endif -%}{%- endfor -%}
      {%- if c > 0 %}
    <button type="button" class="link-pill" data-topic="{{ t | slugify }}" aria-pressed="false">{{ t }} <span class="tag-filter__count">{{ c }}</span></button>
      {%- endif -%}
    {%- endfor %}
  </div>
  {%- endif -%}
  {%- endfor %}
</div>

{% include publication_list.html data_file="publications" %}

<script>
  (function () {
    var bar = document.querySelector(".pub-filter");
    if (!bar) { return; }
    bar.hidden = false;
    var buttons = bar.querySelectorAll("[data-topic]");
    buttons.forEach(function (button) {
      button.addEventListener("click", function () {
        var topic = button.getAttribute("data-topic");
        buttons.forEach(function (b) {
          b.classList.toggle("is-active", b === button);
          b.setAttribute("aria-pressed", String(b === button));
        });
        document.querySelectorAll(".pub-list > li").forEach(function (li) {
          li.hidden = !!topic && (" " + li.getAttribute("data-topics") + " ").indexOf(" " + topic + " ") === -1;
        });
      });
    });
  })();
</script>




## Collaborators

#### People I publish(ed) with
{: .quiet-label}

{% assign all_papers = site.data.publications %}

{% assign coauthors_all = "" | split: "," %}
{% for paper in all_papers %}
  {% if paper.coauthors %}
    {% assign coauthors_all = coauthors_all | concat: paper.coauthors %}
  {% endif %}
{% endfor %}
{% assign coauthors_unique = coauthors_all | uniq | sort %}

<div class="collab-columns">
{% for person in coauthors_unique %}
  {% assign person_url = site.data.people[person] %}
  {% assign links = "" %}
  {% assign is_first = true %}
  {% for paper in all_papers %}
    {% if paper.coauthors contains person %}
      {% assign n = forloop.index %}
      {% if is_first %}
        {% assign links = links | append: '<a href="#paper-' | append: n | append: '">[' | append: n | append: ']</a>' %}
        {% assign is_first = false %}
      {% else %}
        {% assign links = links | append: ', <a href="#paper-' | append: n | append: '">[' | append: n | append: ']</a>' %}
      {% endif %}
    {% endif %}
  {% endfor %}
  <div class="collab-item">
  {% if person_url %}<a href="{{ person_url }}">{{ person }}</a>{% else %}{{ person }}{% endif %}
  <span class="collab-refs">{{ links }}</span>
  </div>
{% endfor %}
</div>




<style>
/* Paper link buttons and abstract toggle: see "Publications" in assets/css/main.scss */



.collab-columns {
  columns: 3 220px;      /* up to 3 columns, each at least 220px wide, auto-collapses on narrow screens */
  column-gap: 1.5em;
}

.collab-item {
  break-inside: avoid-column;  /* keep each person's entry from splitting across columns */
  margin-bottom: 0.1em;
}
</style>
