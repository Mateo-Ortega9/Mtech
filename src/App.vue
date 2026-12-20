<script setup>
import { ref } from 'vue'

const logo = import.meta.env.BASE_URL + 'mtech-logo.jpeg'
const nfcImage = import.meta.env.BASE_URL + 'nfc-tarjeta.webp'
const pitchVideo = ''
const whatsappUrl = 'https://wa.me/qr/STGHCCA32YBOK1?s=p'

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
  { number: '01', title: 'Escuchamos el desafío', text: 'Entendemos tu empresa, tus objetivos y qué servicio puede ayudarte más.' },
  { number: '02', title: 'Diseñamos la solución', text: 'Creamos tu estrategia, página, app o solución NFC con una propuesta clara.' },
  { number: '03', title: 'Te acompañamos', text: 'Te damos soporte y mantenimiento para que todo siga funcionando.' }
]

const benefits = [
  { icon: '◈', title: 'Una mirada integral', text: 'Marketing, diseño y tecnología coordinados en un mismo equipo.' },
  { icon: '↗', title: 'Soluciones que crecen', text: 'Construimos pensando en lo que tu empresa necesita hoy y mañana.' },
  { icon: '♡', title: 'Acompañamiento real', text: 'Estamos presentes después de entregar el proyecto para ayudarte a avanzar.' }
]

const nfcUses = [
  { icon: '◉', title: 'Tarjeta digital', text: 'Compartí tus datos de contacto, redes y formas de encontrarte con un solo toque.' },
  { icon: '▤', title: 'Menú o catálogo', text: 'Llevá a tus clientes directamente a tu menú, catálogo o página de productos.' },
  { icon: '↗', title: 'Promociones', text: 'Conectá una etiqueta NFC con campañas, formularios, reservas o promociones especiales.' }
]

const faqs = [
  { question: '¿Trabajan con emprendimientos y empresas?', answer: 'Sí. Adaptamos cada propuesta al tamaño, objetivo y momento de cada proyecto.' },
  { question: '¿Puedo contratar solo un servicio?', answer: 'Sí. Podés contratar marketing, una página, una app, tecnología NFC o soporte por separado.' },
  { question: '¿También brindan mantenimiento?', answer: 'Sí. Ofrecemos soporte y mantenimiento para páginas, aplicaciones y soluciones NFC.' },
  { question: '¿Cómo empiezo?', answer: 'Escribinos contándonos qué necesitás y coordinamos una primera conversación.' }
]

const openFaq = ref(null)
const menuOpen = ref(false)
const toggleFaq = (index) => {
  openFaq.value = openFaq.value === index ? null : index
}
</script>

<template>
  <header>
    <nav class="container">
      <a class="brand" href="#"><span class="brand-mark logo-mark"><img :src="logo" alt="MTech" /></span><span class="brand-name">MTech</span></a>
      <div class="links" :class="{ open: menuOpen }">
        <a href="#servicios" @click="menuOpen = false">Servicios</a>
        <a href="#diferenciales" @click="menuOpen = false">Por qué MTech</a>
        <a href="#proceso" @click="menuOpen = false">Proceso</a>
        <a href="#contacto" @click="menuOpen = false">Contacto</a>
      </div>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Abrir menú" @click="menuOpen = !menuOpen">
        <span></span><span></span><span></span>
      </button>
    </nav>
  </header>

  <main>
    <section class="container hero">
      <div class="hero-copy">
        <div class="eyebrow"><span class="eyebrow-dot"></span> Marketing y tecnología</div>
        <h1>Tu empresa, <span>mejor conectada.</span></h1>
        <p class="hero-lead">Creamos estrategias, experiencias digitales y herramientas tecnológicas para que tu negocio se vea profesional y avance con claridad.</p>
        <div class="actions">
          <a class="button" href="#servicios">Conocé nuestros servicios <span>↓</span></a>
          <a class="button secondary" href="#contacto">Contanos tu idea</a>
        </div>
        <div class="hero-note"><span>✓</span> Ideas claras · tecnología útil · acompañamiento cercano</div>
      </div>
      <div class="hero-card" aria-label="Presentación de MTech">
        <div class="hero-orbit orbit-one"></div><div class="hero-orbit orbit-two"></div>
        <div class="hero-card-label">MTECH / DIGITAL PARTNER</div>
        <div class="terminal">
          <div class="dim">// tu próximo proyecto</div><br>
          <div><span class="accent">const</span> idea = <span class="lime">"hacerlo posible"</span>;</div>
          <div><span class="accent">const</span> result = MTech.create(idea);</div><br>
          <div class="dim">→ marketing que conecta</div>
          <div class="dim">→ tecnología que funciona</div>
          <div class="dim">→ soporte que acompaña</div><br>
          <div><span class="lime">✓ listo para crecer</span></div>
        </div>
      </div>
    </section>

    <section id="servicios">
      <div class="container">
        <div class="section-heading section-heading-row">
          <div><div class="eyebrow">Lo que ofrecemos</div><h2>Todo lo que tu empresa necesita para avanzar.</h2></div>
          <p>Unimos creatividad, estrategia y tecnología en soluciones claras para cada etapa de tu proyecto.</p>
        </div>
        <div class="grid">
          <article v-for="service in services" :key="service.title" class="card">
            <div class="icon">{{ service.icon }}</div><h3>{{ service.title }}</h3><p>{{ service.text }}</p><span class="card-arrow">↗</span>
          </article>
        </div>
      </div>
    </section>

    <section id="diferenciales" class="soft-section">
      <div class="container">
        <div class="section-heading"><div class="eyebrow">Por qué MTech</div><h2>Un equipo para pensar, crear y acompañar.</h2></div>
        <div class="benefit-grid">
          <article v-for="benefit in benefits" :key="benefit.title" class="benefit"><div class="benefit-icon">{{ benefit.icon }}</div><div><h3>{{ benefit.title }}</h3><p>{{ benefit.text }}</p></div></article>
        </div>
      </div>
    </section>

    <section id="proceso">
      <div class="container">
        <div class="section-heading"><div class="eyebrow">Nuestro proceso</div><h2>De la primera charla a una solución que funciona.</h2></div>
        <div class="steps">
          <article v-for="step in steps" :key="step.number" class="step"><strong>{{ step.number }}</strong><h3>{{ step.title }}</h3><p>{{ step.text }}</p></article>
        </div>
      </div>
    </section>


    <section class="nfc-section">
      <div class="container">
        <div class="section-heading section-heading-row">
          <div><div class="eyebrow">NFC en acción</div><h2>Una tecnología simple para conectar mejor.</h2></div>
          <p>Convertimos un toque en una experiencia digital rápida, útil y fácil de actualizar.</p>
        </div>
        <div class="nfc-feature">
          <img :src="nfcImage" alt="Tarjeta NFC personalizable para reseñas y valoraciones" />
          <div>
            <div class="eyebrow">Tarjetas personalizables</div>
            <h3>Tarjetas NFC de valoración para cada emprendimiento.</h3>
            <p>Personalizamos la tarjeta con la identidad de tu negocio para que tus clientes puedan dejar una reseña o valoración con un solo toque.</p>
          </div>
        </div>
        <div class="nfc-grid">
          <article v-for="use in nfcUses" :key="use.title" class="nfc-card">
            <div class="nfc-number">{{ use.icon }}</div>
            <h3>{{ use.title }}</h3>
            <p>{{ use.text }}</p>
          </article>
        </div>
      </div>
    </section>

    <section class="social-section" aria-labelledby="social-title">
      <div class="container">
        <div class="section-heading"><div class="eyebrow">Estamos en contacto</div><h2 id="social-title">Seguinos y escribinos por donde prefieras.</h2><p>Conocé nuestras novedades, consultanos por WhatsApp o encontranos en redes sociales.</p></div>
        <div class="social-grid">
          <a class="social-card instagram" href="https://www.instagram.com/mtech.tecnologia7/" target="_blank" rel="noreferrer"><span class="social-icon">◎</span><span><strong>Instagram</strong><small>Ideas, proyectos y novedades</small></span><span class="arrow">↗</span></a>
          <a class="social-card whatsapp" :href="whatsappUrl" target="_blank" rel="noreferrer"><span class="social-icon">◔</span><span><strong>WhatsApp</strong><small>Hablemos directamente</small></span><span class="arrow">↗</span></a>
          <a class="social-card facebook" href="https://facebook.com/" target="_blank" rel="noreferrer"><span class="social-icon">f</span><span><strong>Facebook</strong><small>Noticias y contenido</small></span><span class="arrow">↗</span></a>
        </div>
      </div>
    </section>


    <section class="pitch-section" aria-labelledby="pitch-title">
      <div class="container pitch-layout">
        <div class="pitch-copy">
          <div class="eyebrow">Conocé al equipo</div>
          <h2 id="pitch-title">Detrás de cada solución hay personas con ganas de ayudarte.</h2>
          <p>Muy pronto vas a poder conocer a quienes forman MTech y cómo trabajamos para convertir ideas en proyectos reales.</p>
          <a class="text-link" href="#contacto">Hablemos sobre tu proyecto ↗</a>
        </div>
        <div class="pitch-video">
          <video v-if="pitchVideo" controls :src="pitchVideo" poster="" aria-label="Video de presentación del equipo"></video>
          <div v-else class="video-placeholder">
            <div class="play-badge">▶</div>
            <strong>Video pitch de MTech</strong>
            <span>Próximamente</span>
          </div>
        </div>
      </div>
    </section>

    <section class="faq-section">
      <div class="container faq-layout">
        <div class="section-heading"><div class="eyebrow">Preguntas frecuentes</div><h2>¿Tenés alguna duda?</h2><p>Estas son algunas respuestas rápidas. Si no encontrás lo que buscás, escribinos.</p><a class="text-link" href="#contacto">Hacer otra consulta ↗</a></div>
        <div class="faq-list">
          <article v-for="(faq, index) in faqs" :key="faq.question" class="faq-item" :class="{ open: openFaq === index }">
            <button class="faq-question" @click="toggleFaq(index)"><span>{{ faq.question }}</span><span class="faq-plus">{{ openFaq === index ? '−' : '+' }}</span></button>
            <p v-if="openFaq === index" class="faq-answer">{{ faq.answer }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="contacto">
      <div class="container">
        <div class="cta"><div><div class="eyebrow">Empecemos</div><h2>¿Querés llevar tu empresa al próximo nivel?</h2><p>Contanos qué tenés en mente y pensemos juntos el próximo paso.</p><a class="email-link" href="mailto:mtech.tecnologiadigital@gmail.com">mtech.tecnologiadigital@gmail.com</a></div><a class="button" href="https://mail.google.com/mail/?view=cm&fs=1&to=mtech.tecnologiadigital@gmail.com" target="_blank" rel="noreferrer">Enviar email <span>↗</span></a></div>
      </div>
    </section>
  </main>

  <a class="floating-whatsapp" :href="whatsappUrl" target="_blank" rel="noreferrer" aria-label="Escribinos por WhatsApp"><span>◔</span><b>¿Hablamos?</b></a>

  <footer><div class="container footer-inner"><a class="brand" href="#"><span class="brand-mark logo-mark"><img :src="logo" alt="MTech" /></span><span class="brand-name">MTech</span></a><span>Marketing y tecnología para empresas.</span><span>© 2026 MTech</span></div></footer>
</template>
