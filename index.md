---
title: Y2Z apps
---
# Y2Z apps

Small Android apps for PDFs. Your files stay on your device.

| App | |
|---|---|
{% assign policies = site.pages | where_exp: "p", "p.application_id" | sort: "app" -%}
{% for policy in policies -%}
| {{ policy.app }} | [Privacy policy]({{ policy.url | relative_url }}) |
{% endfor %}

Provider: {{ site.provider.name }}, {{ site.provider.address }} · Contact:
[{{ site.provider.contact }}](mailto:{{ site.provider.contact }})
