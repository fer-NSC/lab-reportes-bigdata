---
layout: default
title: Reportes de Laboratorio — Big Data AVY1101
---

# 📝 Reportes de Laboratorio

**Asignatura:** AVY1101 Big Data — Sección 004D  
**Equipo:** Javiera Acuña · Victoria Roa · Eduardo Guzmán · Fernando Silva

---

## Reportes disponibles

{% for page in site.pages %}
{% if page.path contains 'reportes/' %}
- [{{ page.title }}]({{ page.url | relative_url }})
{% endif %}
{% endfor %}
