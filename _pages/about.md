---
title: About Magic Lab
subtitle: An independent studio making apps and games.
description: We design, build, and support native mobile apps for iOS and Android that feel perfectly at home on every device.
permalink: /about/
lang-ref: about
---

{% assign t = site.data.translations[site.active_lang] %}
{{ t.about.content | default: site.data.translations.en.about.content | markdownify }}
