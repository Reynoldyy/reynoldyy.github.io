<h2 id="publications" class="publications-heading">Publications</h2>

<div class="publications" markdown="0">
<ol class="bibliography">
{% for link in site.data.publications.main %}
<li>
<div class="pub-row">
<div class="col-sm-3 abbr{% unless link.image %} no-teaser{% endunless %}">
{% if link.image %}{% assign teaser_href = link.title_link | default: link.page | default: link.paper | default: link.pdf %}{% if teaser_href %}<a href="{{ teaser_href }}" target="_blank" rel="noopener" class="teaser-link">{% endif %}<img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="{{ link.title | strip_html | escape }}" loading="lazy">{% if teaser_href %}</a>{% endif %}{% endif %}
{% if link.conference_short %}<abbr class="badge{% unless link.image %} badge-static{% endunless %}">{{ link.conference_short }}</abbr>{% endif %}
</div>
<div class="col-sm-9">
{% assign main_href = link.title_link | default: link.page | default: link.paper | default: link.pdf %}
<div class="title">{% if main_href %}<a href="{{ main_href }}" target="_blank" rel="noopener">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
<div class="author">{{ link.authors }}</div>
<div class="periodical"><em>{{ link.conference }}</em></div>
{% if link.tldr %}<div class="pub-tldr">{{ link.tldr }}</div>{% endif %}
<div class="links">{% if link.page %}<a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Project Page</a>{% endif %}{% if link.paper %}<a href="{{ link.paper }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Paper (ACM)</a>{% endif %}{% if link.arxiv %}<a href="{{ link.arxiv }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">{{ link.arxiv_label | default: "arXiv" }}</a>{% endif %}{% if link.pdf %}<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>{% endif %}{% if link.code %}<a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Code</a>{% endif %}{% if link.bibtex %}<button type="button" class="btn btn-sm z-depth-0 bibtex-toggle" data-target="bib-{{ link.id | default: forloop.index }}" aria-expanded="false">BibTeX</button>{% endif %}{% if link.stars %}<span class="pub-stars" title="GitHub Stars">&#9733; {{ link.stars }}</span>{% endif %}{% if link.notes %}<span class="notes">{{ link.notes }}</span>{% endif %}{% if link.others %}{{ link.others }}{% endif %}</div>
{% if link.bibtex %}<div id="bib-{{ link.id | default: forloop.index }}" class="bibtex-box"><button type="button" class="bibtex-copy">Copy</button><pre>{{ link.bibtex | strip | escape }}</pre></div>{% endif %}
</div>
</div>
</li>
{% endfor %}
</ol>
</div>
