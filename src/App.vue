<script setup>
const services = [
  { icon: '✦', title: 'Marketing para empresas', text: 'Ayudamos a que tu empresa se muestre mejor, llegue a más personas y convierta oportunidades en clientes.' },
  { icon: '⌘', title: 'Páginas web', text: 'Diseñamos páginas modernas, rápidas y adaptadas a celulares para presentar tu negocio de forma profesional.' },
  { icon: '▣', title: 'Aplicaciones', text: 'Desarrollamos apps y herramientas digitales para mejorar la atención, las ventas y la gestión de tu empresa.' },
  { icon: '⌁', title: 'Tecnología NFC', text: 'Vendemos tarjetas, etiquetas y soluciones NFC, con instalación, configuración y servicio para tus páginas.' },
  { icon: '↗', title: 'Automatización', text: 'Optimizamos tareas repetitivas para que ahorres tiempo y puedas concentrarte en hacer crecer tu negocio.' },
  { icon: '✧', title: 'Diseño digital', text: 'Creamos una identidad visual y experiencias simples para que tu marca se vea profesional y sea fácil de recordar.' },
  { icon: '⚙', title: 'Soluciones a medida', text: 'Analizamos lo que necesitás y desarrollamos herramientas personalizadas para los desafíos de tu empresa.' },
  { icon: '✓', title: 'Soporte y mantenimiento', text: 'Acompañamos tus páginas, apps y soluciones NFC para mantenerlas actualizadas y funcionando.' }
]

const steps = [
  { number: '01 / ENTENDER', title: 'Escuchamos el desafío', text: 'Entendemos tu empresa, tus objetivos y qué servicio puede ayudarte más.' },
  { number: '02 / CONSTRUIR', title: 'Diseñamos la solución', text: 'Creamos tu estrategia, página, app o solución NFC con una propuesta clara.' },
  { number: '03 / IMPULSAR', title: 'Te acompañamos', text: 'Te damos soporte y mantenimiento para que todo siga funcionando.' }
]
</script>

<template>
  <header>
    <nav class="container">
      <a class="brand" href="#"><span class="brand-mark">M</span> MTech</a>
      <div class="links">
        <a href="#servicios">Servicios</a>
        <a href="#proceso">Cómo trabajamos</a>
        <a href="#contacto">Contacto</a>
      </div>
      <a class="button" href="#contacto">Hablemos</a>
    </nav>
  </header>

  <main>
    <section class="container hero">
      <div>
        <div class="eyebrow">Marketing y tecnología</div>
        <h1>Convertimos ideas en <span>soluciones reales.</span></h1>
        <p>En MTech impulsamos empresas con marketing, páginas web, aplicaciones y tecnología NFC, además de soporte para que todo siga funcionando.</p>
        <div class="actions">
          <a class="button" href="#servicios">Conocé lo que hacemos</a>
          <a class="button secondary" href="#contacto">Contanos tu idea →</a>
        </div>
      </div>
      <div class="hero-card" aria-label="Presentación de MTech">
        <div class="terminal">
          <div class="dim">// mtech / solution.build()</div><br>
          <div><span class="accent">const</span> idea = <span class="lime">"tu próximo proyecto"</span>;</div>
          <div><span class="accent">const</span> result = MTech.create(idea);</div><br>
          <div class="dim">→ marketing que conecta</div>
          <div class="dim">→ tecnología que funciona</div>
          <div class="dim">→ soporte que acompaña</div><br>
          <div><span class="lime">✓ proyecto listo para crecer</span></div>
        </div>
      </div>
    </section>

    <section id="servicios">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Lo que ofrecemos</div>
          <h2>Marketing y tecnología para hacer crecer tu empresa.</h2>
          <p>Te ayudamos a comunicar mejor tu marca, digitalizar tu negocio y mantener tus herramientas funcionando.</p>
        </div>
        <div class="grid">
          <article v-for="service in services" :key="service.title" class="card">
            <div class="icon">{{ service.icon }}</div>
            <h3>{{ service.title }}</h3>
            <p>{{ service.text }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="proceso">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Nuestro proceso</div>
          <h2>Te acompañamos antes, durante y después.</h2>
        </div>
        <div class="steps">
          <article v-for="step in steps" :key="step.number" class="step">
            <strong>{{ step.number }}</strong>
            <h3>{{ step.title }}</h3>
            <p>{{ step.text }}</p>
          </article>
        </div>
      </div>
    </section>


    <section class="social-section" aria-labelledby="social-title">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Estamos en contacto</div>
          <h2 id="social-title">Seguinos y escribinos por donde prefieras.</h2>
          <p>Conocé nuestras novedades, consultanos por WhatsApp o encontranos en redes sociales.</p>
        </div>
        <div class="social-grid">
          <a class="social-card instagram" href="https://instagram.com/" target="_blank" rel="noreferrer">
            <span class="social-icon">◎</span><span><strong>Instagram</strong><small>Ideas, proyectos y novedades</small></span><span class="arrow">↗</span>
          </a>
          <a class="social-card whatsapp" href="https://wa.me/" target="_blank" rel="noreferrer">
            <span class="social-icon">◔</span><span><strong>WhatsApp</strong><small>Hablemos directamente</small></span><span class="arrow">↗</span>
          </a>
          <a class="social-card facebook" href="https://facebook.com/" target="_blank" rel="noreferrer">
            <span class="social-icon">f</span><span><strong>Facebook</strong><small>Noticias y contenido</small></span><span class="arrow">↗</span>
          </a>
        </div>
      </div>
    </section>

    <section id="contacto">
      <div class="container">
        <div class="cta">
          <h2>¿Querés llevar tu empresa al próximo nivel? Hablemos.</h2>
          <a class="button" href="mailto:hola@mtech.com">Escribinos →</a>
        </div>
      </div>
    </section>
  </main>

  <footer><div class="container">© 2026 MTech. Marketing y tecnología para empresas.</div></footer>
</template>
