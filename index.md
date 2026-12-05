---
title: Security advisories
---

Security advisories for [Liquidsoap](https://www.liquidsoap.info/), newest
first.

| Advisory | Disclosed | Severity | Fixed in |
| -------- | --------- | -------- | -------- |
{% assign advisories = site.advisories | sort: "advisory" | reverse -%}
{% for a in advisories -%}
| [{{ a.advisory }}: {{ a.title }}]({{ a.url | relative_url }}) | {{ a.disclosed }} | {{ a.severity }} | {{ a.fixed }} |
{% endfor %}

Reporting a security issue
--------------------------

Please do not open a public issue. Send a private message to a maintainer on
our [Discord](http://chat.liquidsoap.info/) instead.

<center><a href="https://www.liquidsoap.info/"><img src="https://www.liquidsoap.info/assets/img/bottle_invert.png" alt="Liquidsoap" height="100px" style="margin-top: 50px;"/></a></center>
