---
permalink: /phd_invite/
title: "PhD Defense — Jérémie Dentan"
excerpt: "Add the PhD defense of Jérémie Dentan to your calendar."
author_profile: false
---

<p class="notice--info">
  <strong>PhD Defense — Jérémie Dentan</strong><br>
  « Measuring and Improving the Trustworthiness of Language Models: Privacy,
  Reliability and Robustness »<br>
  Sunday, January 18<sup>th</sup> 2027, 15:00–18:00 (Paris time)<br>
  Gilles Kahn room, Turing Building, École Polytechnique, Palaiseau
</p>

<p>
  <a class="btn btn--large"
     href="/assets/files/PhD-Defense-Jeremie-Dentan.ics"
     download="PhD-Defense-Jeremie-Dentan.ics"
     data-ics>
    Add to calendar (.ics)
  </a>
</p>

<p>
  Or <a href="https://calendar.google.com/calendar/render?action=TEMPLATE&text=PhD%20Defense%20%E2%80%94%20J%C3%A9r%C3%A9mie%20Dentan&dates=20270118T140000Z/20270118T170000Z&details=PhD%20defense%20of%20J%C3%A9r%C3%A9mie%20Dentan%2C%20followed%20by%20a%20buffet.%20Please%20confirm%20attendance%20before%20January%2013th%2C%202027%2C%20by%20email%20to%20jeremie.dentan%40polytechnique.edu.&location=Gilles%20Kahn%20room%2C%20Turing%20Building%2C%201%20rue%20Honor%C3%A9%20d%27Estienne%20d%27Orves%2C%2091120%20Palaiseau%2C%20France" target="_blank" rel="noopener">add it to Google Calendar</a>.
</p>

<p>
  <small>
    The button downloads a calendar file (<code>.ics</code>); open it and choose
    “Add All” to import the event once — it will not subscribe you to anything.
  </small>
</p>

<script>
  (function () {
    var link = document.querySelector('a[data-ics]');
    if (!link || 'download' in HTMLAnchorElement.prototype) return;
    link.addEventListener('click', function (e) {
      e.preventDefault();
      fetch(link.href)
        .then(function (r) { return r.blob(); })
        .then(function (blob) {
          var url = URL.createObjectURL(blob);
          var a = document.createElement('a');
          a.href = url;
          a.download = link.getAttribute('download');
          document.body.appendChild(a);
          a.click();
          a.remove();
          URL.revokeObjectURL(url);
        });
    });
  })();
</script>
