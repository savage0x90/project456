# project456
// Particles
particlesJS("particles-js", {
  particles: {
    number: { value: 80 },
    color: { value: "#F7DF1E" },
    shape: { type: "circle" },
    opacity: { value: 0.5 },
    size: { value: 3 },
    line_linked: { enable: true, color: "#F7DF1E", opacity: 0.2 },
    move: { speed: 2 }
  },
  interactivity: {
    events: { onhover: { enable: true, mode: "repulse" } }
  }
});

// Menu mobile
document.querySelector('.hamburger').addEventListener('click', () => {
  document.querySelector('.nav-links').classList.toggle('active');
});

// GSAP + ScrollTrigger
gsap.registerPlugin(ScrollTrigger);

gsap.from(".hero h1", { y: 100, opacity: 0, duration: 1.5, ease: "power4.out" });
gsap.from(".subtitle", { y: 50, opacity: 0, delay: 0.8, duration: 1 });
gsap.from(".cta", { scale: 0, delay: 1.5, duration: 0.8 });

ScrollReveal().reveal('.skill-card', { delay: 200, distance: '50px', origin: 'bottom', interval: 200 });

// Dark mode automático (bônus)
if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
  document.body.style.background = '#0f0f0f';
}
