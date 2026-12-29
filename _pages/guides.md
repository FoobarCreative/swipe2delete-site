---
layout: page
title: iPhone Photo Cleanup Guides
seo_title: "iPhone Photo Cleanup Guides: Delete, Recover and Free Up Space"
short_title: "All guides"
description: "Step by step guides to cleaning up your iPhone photos: delete screenshots and videos, recover deleted photos, empty Recently Deleted and free up iCloud storage."
permalink: /guides/
last_updated: 2026-12-29
include_in_header: false
include_in_footer: false
---

# iPhone photo cleanup guides

Plain, step by step guides to clearing out your camera roll and getting storage back on iPhone and iPad.

{% assign all_guides = site.guides | sort: "title" %}
<div class="related-guides" style="display: grid; gap: 1em; margin-top: 1.5em;">
{% for guide in all_guides %}
<a href="{{ guide.url | relative_url }}" target="_self" style="display: block; padding: 1em; background: #f5f5f5; border-radius: 8px; text-decoration: none; color: inherit; border-left: 4px solid {{ site.default_primary }};">
<strong style="color: {{ site.default_primary }};">{{ guide.title }}</strong>
<p style="margin: 0.5em 0 0 0; font-size: 0.9em; color: #666;">{{ guide.description }}</p>
</a>
{% endfor %}
</div>

## Compare swipe photo cleaners

- [Swipewipe alternatives](/swipewipe-alternative){:target="_self"}
{% assign slidebox_page = site.pages | where: "url", "/slidebox-alternative" | first %}{% if slidebox_page %}- [Slidebox alternatives](/slidebox-alternative){:target="_self"}{% endif %}
