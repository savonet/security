---
title: Security advisories
---

Security advisories for [Liquidsoap](https://www.liquidsoap.info/), newest
first.

{% assign advisories = site.advisories | sort: "advisory" | reverse -%}
{% if advisories.size == 0 -%}
No advisories have been published yet.
{% else -%}
| Advisory | Disclosed | Severity | Fixed in |
| -------- | --------- | -------- | -------- |
{% for a in advisories -%}
| [{{ a.advisory }}: {{ a.title }}]({{ a.url | relative_url }}) | {{ a.disclosed }} | {{ a.severity }} | {{ a.fixed }} |
{% endfor -%}
{% endif %}

Reporting a security issue
--------------------------

Please do not open a public issue. Use [GitHub's private vulnerability
reporting](https://github.com/savonet/liquidsoap/security/advisories/new)
instead: only the maintainers can see your report.

<center><a href="https://www.liquidsoap.info/"><img src="https://www.liquidsoap.info/assets/img/bottle_invert.png" alt="Liquidsoap" height="100px" style="margin-top: 50px;"/></a></center>
