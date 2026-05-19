// ============================================
// src/app/App.tsx
// ============================================
import { Navigation } from './components/Navigation';
import { HeroSection } from './components/HeroSection';
import { TestimonialsSection } from './components/TestimonialsSection';
import { ProcessSection } from './components/ProcessSection';
import { CTASection } from './components/CTASection';
import { Footer } from './components/Footer';
import { StickyWhatsAppCTA } from './components/StickyWhatsAppCTA';

export default function App() {
  return (
    <div className="w-full">
      <Navigation />
      <HeroSection />
      <TestimonialsSection />
      <ProcessSection />
      <CTASection />
      <Footer />
      <StickyWhatsAppCTA />
    </div>
  );
}

// ============================================
// src/utils/smoothScroll.ts
// ============================================
export const smoothScrollTo = (elementId: string, offsetPx: number = 80) => {
  if (elementId === '#' || elementId === '#top') {
    window.scrollTo({
      top: 0,
      behavior: 'smooth'
    });
    return;
  }

  const target = document.querySelector(elementId);

  if (target) {
    const elementPosition = target.getBoundingClientRect().top;
    const offsetPosition = elementPosition + window.pageYOffset - offsetPx;

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    });
  }
};

// ============================================
// src/app/components/Navigation.tsx
// ============================================
import { motion } from 'motion/react';
import { AxisLogo } from './AxisLogo';
import { MobileMenu } from './MobileMenu';
import { smoothScrollTo } from '../../utils/smoothScroll';

export function Navigation() {
  return (
    <motion.nav
      className="fixed top-0 left-0 right-0 z-50 px-6 md:px-8 py-5 md:py-6 bg-[#0a0e14]/90 backdrop-blur-md border-b border-[#00d9ff]/10"
      initial={{ y: -100 }}
      animate={{ y: 0 }}
      transition={{ duration: 0.8, ease: "easeOut" }}
    >
      <div className="max-w-7xl mx-auto flex justify-between items-center">
        <motion.button
          onClick={() => smoothScrollTo('#')}
          className="flex items-center gap-3 cursor-pointer"
          whileHover={{ scale: 1.05 }}
          whileTap={{ scale: 0.95 }}
          aria-label="Volver al inicio"
        >
          <div className="relative">
            <AxisLogo className="w-20 md:w-24 h-auto" />
            <div className="absolute top-1/2 left-0 right-0 h-px bg-[#00d9ff]/30" />
          </div>
        </motion.button>

        <div className="hidden md:flex items-center gap-10 text-white/80 font-light">
          <button
            onClick={() => smoothScrollTo('#testimonios')}
            className="hover:text-[#00d9ff] transition-colors tracking-wide text-sm"
          >
            Casos de Éxito
          </button>
          <button
            onClick={() => smoothScrollTo('#proceso')}
            className="hover:text-[#00d9ff] transition-colors tracking-wide text-sm"
          >
            El Proceso
          </button>
          <motion.a
            href="https://calendly.com/axis-branding/diagnostico"
            target="_blank"
            rel="noopener noreferrer"
            className="border-2 border-[#00d9ff] bg-[#00d9ff] text-[#0a0e14] px-6 py-2.5 hover:bg-transparent hover:text-[#00d9ff] transition-all tracking-wide text-sm font-semibold"
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
          >
            Inicia tu Transformación
          </motion.a>
        </div>

        <MobileMenu />
      </div>
    </motion.nav>
  );
}

// ============================================
// src/app/components/MobileMenu.tsx
// ============================================
import { motion, AnimatePresence } from 'motion/react';
import { X, Menu } from 'lucide-react';
import { useState, useEffect } from 'react';
import { AxisLogo } from './AxisLogo';
import { smoothScrollTo } from '../../utils/smoothScroll';

export function MobileMenu() {
  const [isOpen, setIsOpen] = useState(false);

  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = 'unset';
    }
    return () => {
      document.body.style.overflow = 'unset';
    };
  }, [isOpen]);

  const menuItems = [
    { label: 'Inicio', href: '#' },
    { label: 'Casos de Éxito', href: '#testimonios' },
    { label: 'El Proceso', href: '#proceso' },
  ];

  const handleLinkClick = (href: string) => {
    setIsOpen(false);
    setTimeout(() => {
      smoothScrollTo(href);
    }, 300);
  };

  return (
    <>
      <motion.button
        className="md:hidden relative z-50 w-10 h-10 flex items-center justify-center text-white"
        onClick={() => setIsOpen(!isOpen)}
        whileTap={{ scale: 0.9 }}
        aria-label="Menú de navegación"
      >
        {isOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
      </motion.button>

      <AnimatePresence>
        {isOpen && (
          <motion.div
            className="fixed inset-0 bg-[#0a0e14] z-40 md:hidden"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 0.3 }}
          >
            <div className="absolute inset-0 opacity-5">
              <div className="w-full h-full" style={{
                backgroundImage: `repeating-linear-gradient(0deg, transparent, transparent 50px, white 50px, white 51px), repeating-linear-gradient(90deg, transparent, transparent 50px, white 50px, white 51px)`
              }} />
            </div>

            <motion.div
              className="relative h-full flex flex-col justify-center items-center px-8"
              initial={{ y: 50, opacity: 0 }}
              animate={{ y: 0, opacity: 1 }}
              exit={{ y: 50, opacity: 0 }}
              transition={{ delay: 0.1, duration: 0.4 }}
            >
              <div className="absolute top-6 left-8">
                <AxisLogo className="w-20 h-auto" />
              </div>

              <nav className="space-y-8 mb-12">
                {menuItems.map((item, i) => (
                  <motion.div
                    key={item.href}
                    initial={{ x: -50, opacity: 0 }}
                    animate={{ x: 0, opacity: 1 }}
                    transition={{ delay: 0.2 + i * 0.1, duration: 0.4 }}
                  >
                    <button
                      onClick={() => handleLinkClick(item.href)}
                      className="block text-4xl font-light text-white/90 hover:text-[#00d9ff] transition-colors tracking-tight"
                    >
                      {item.label}
                    </button>
                  </motion.div>
                ))}
              </nav>

              <motion.div
                initial={{ y: 30, opacity: 0 }}
                animate={{ y: 0, opacity: 1 }}
                transition={{ delay: 0.6, duration: 0.4 }}
                className="w-full max-w-sm"
              >
                <motion.a
                  href="https://calendly.com/axis-branding/diagnostico"
                  target="_blank"
                  rel="noopener noreferrer"
                  className="block w-full bg-[#00d9ff] text-[#0a0e14] py-5 text-center text-base tracking-wider font-semibold shadow-[0_0_30px_rgba(0,217,255,0.3)]"
                  onClick={() => setIsOpen(false)}
                  whileTap={{ scale: 0.95 }}
                >
                  INICIA TU TRANSFORMACIÓN
                </motion.a>

                <motion.p
                  className="text-sm text-white/60 font-light text-center mt-4 tracking-wide"
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  transition={{ delay: 0.8, duration: 0.4 }}
                >
                  <span className="text-[#00d9ff]">✓</span> 15 minutos · Sin compromiso
                </motion.p>
              </motion.div>

              <motion.div
                className="absolute bottom-8 left-0 right-0 flex justify-center gap-6"
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                transition={{ delay: 0.9, duration: 0.4 }}
              >
                <a
                  href="https://instagram.com/axis.sas"
                  target="_blank"
                  rel="noopener noreferrer"
                  className="text-white/60 hover:text-[#00d9ff] transition-colors text-sm tracking-wider"
                >
                  Instagram
                </a>
              </motion.div>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}

// ============================================
// src/app/components/HeroSection.tsx
// ============================================
import { motion } from 'motion/react';
import heroImage from 'figma:asset/298276b977fb77f315505807b592ce4ba8202a11.png';

export function HeroSection() {
  return (
    <section className="relative min-h-screen bg-[#0a0e14] flex items-center justify-center overflow-hidden py-20 md:py-0">
      <div className="absolute inset-0 opacity-5">
        <div className="w-full h-full" style={{
          backgroundImage: `repeating-linear-gradient(0deg, transparent, transparent 60px, white 60px, white 61px), repeating-linear-gradient(90deg, transparent, transparent 60px, white 60px, white 61px)`
        }} />
      </div>

      <motion.div
        className="absolute top-1/4 right-1/4 w-40 h-40 md:w-64 md:h-64 border border-[#00d9ff]/10 rounded-full"
        animate={{ scale: [1, 1.15, 1], rotate: [0, 180, 360] }}
        transition={{ duration: 25, repeat: Infinity, ease: "linear" }}
      />

      <motion.div
        className="absolute bottom-1/4 left-1/4 w-32 h-32 md:w-48 md:h-48 border border-[#00d9ff]/10 rounded-full"
        animate={{ scale: [1, 1.1, 1], rotate: [360, 180, 0] }}
        transition={{ duration: 20, repeat: Infinity, ease: "linear" }}
      />

      <div className="relative z-10 w-full max-w-7xl mx-auto px-6 md:px-12">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-16 lg:gap-24 items-center">
          <motion.div
            className="text-center lg:text-left space-y-8 order-2 lg:order-1"
            initial={{ opacity: 0, x: -30 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ duration: 0.9, ease: "easeOut" }}
          >
            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.2, duration: 0.7 }}
            >
              <div className="inline-block">
                <div className="w-12 h-px bg-[#00d9ff] mb-4" />
                <p className="text-xs uppercase tracking-[0.3em] text-[#00d9ff]">
                  BRANDING PERSONAL PREMIUM
                </p>
              </div>
            </motion.div>

            <motion.h1
              className="text-5xl md:text-6xl lg:text-7xl font-bold text-white leading-[1.1] tracking-tight"
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.3, duration: 0.7 }}
            >
              Tienes talento,{' '}
              <span className="text-[#00d9ff]">pero tu marca no lo demuestra</span>
            </motion.h1>

            <motion.p
              className="text-lg md:text-xl text-white/70 font-light leading-relaxed max-w-xl"
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.4, duration: 0.7 }}
            >
              <span className="text-[#00d9ff] font-medium">Branding personal</span> de alto impacto para <span className="text-[#00d9ff] font-medium">profesionales</span>.<br />
              Comunicamos tu <span className="text-[#00d9ff] font-medium">valor</span> con precisión y <span className="text-[#00d9ff] font-medium">claridad</span>.
            </motion.p>

            <motion.div
              className="pt-4 space-y-4"
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.5, duration: 0.7 }}
            >
              <motion.a
                href="https://calendly.com/axis-branding/diagnostico"
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-3 bg-[#00d9ff] text-[#0a0e14] px-12 py-5 text-base tracking-wider font-semibold hover:bg-[#0a0e14] hover:text-[#00d9ff] hover:border-2 hover:border-[#00d9ff] transition-all shadow-[0_0_30px_rgba(0,217,255,0.3)] hover:shadow-[0_0_40px_rgba(0,217,255,0.5)]"
                whileHover={{ scale: 1.03, y: -2 }}
                whileTap={{ scale: 0.98 }}
              >
                <svg className="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
                </svg>
                INICIA TU TRANSFORMACIÓN
              </motion.a>

              <motion.p
                className="text-sm text-white/60 font-light tracking-wide flex items-center justify-center lg:justify-start gap-2 flex-wrap"
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                transition={{ delay: 0.7, duration: 0.7 }}
              >
                <span className="text-[#00d9ff]">✓</span>
                Diagnóstico gratuito de 15 min
                <span className="text-white/40">·</span>
                Sin compromiso
                <span className="text-white/40">·</span>
                100% estratégico
              </motion.p>
            </motion.div>
          </motion.div>

          <motion.div
            className="relative order-1 lg:order-2"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ duration: 1, ease: "easeOut", delay: 0.2 }}
          >
            <motion.div
              className="absolute inset-0 border-2 border-[#00d9ff]/20 -m-4"
              animate={{ opacity: [0.2, 0.4, 0.2] }}
              transition={{ duration: 3, repeat: Infinity, ease: "easeInOut" }}
              style={{ boxShadow: "0 0 50px rgba(0, 217, 255, 0.2)" }}
            />

            <motion.img
              src={heroImage}
              alt="AXIS - Tu marca personal profesionalizada"
              className="w-full h-auto relative z-10"
              initial={{ y: 20 }}
              animate={{ y: 0 }}
              transition={{ duration: 0.9, ease: "easeOut", delay: 0.3 }}
            />
          </motion.div>
        </div>
      </div>

      <div className="absolute bottom-0 left-0 right-0 h-32 bg-gradient-to-t from-[#0a0e14] to-transparent pointer-events-none" />
    </section>
  );
}

// ============================================
// src/app/components/TestimonialsSection.tsx
// ============================================
import { motion } from 'motion/react';
import { Quote, Star, Award, Shield, CheckCircle } from 'lucide-react';

export function TestimonialsSection() {
  const testimonials = [
    {
      name: 'María Rodríguez',
      role: 'Consultora de Negocios',
      image: 'https://images.unsplash.com/photo-1762522926984-e721bff0d6c6?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxwcm9mZXNzaW9uYWwlMjB3b21hbiUyMGVsZWdhbnQlMjBidXNpbmVzcyUyMHBvcnRyYWl0fGVufDF8fHx8MTc3NDU1NzkwMnww&ixlib=rb-4.1.0&q=80&w=1080',
      quote: 'AXIS transformó completamente mi presencia profesional. Ahora mis clientes me perciben al nivel de expertise que realmente tengo.',
      result: '+300% en consultas calificadas',
      rating: 5
    },
    {
      name: 'Carlos Mendoza',
      role: 'Coach Ejecutivo',
      image: 'https://images.unsplash.com/photo-1769636929231-3cd7f853d038?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxwcm9mZXNzaW9uYWwlMjBtYW4lMjBidXNpbmVzcyUyMHN1aXQlMjBwb3J0cmFpdCUyMGNvbmZpZGVudHxlbnwxfHx8fDE3NzQ1NTc5MDF8MA&ixlib=rb-4.1.0&q=80&w=1080',
      quote: 'Finalmente encontré claridad en mi mensaje. El proceso de AXIS es meticuloso y los resultados son innegables.',
      result: 'Duplicó sus tarifas en 6 meses',
      rating: 5
    },
    {
      name: 'Ana Martínez',
      role: 'Arquitecta',
      image: 'https://images.unsplash.com/photo-1762522926984-e721bff0d6c6?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxwcm9mZXNzaW9uYWwlMjB3b21hbiUyMGVsZWdhbnQlMjBidXNpbmVzcyUyMHBvcnRyYWl0fGVufDF8fHx8MTc3NDU1NzkwMnww&ixlib=rb-4.1.0&q=80&w=1080',
      quote: 'Mi marca ahora refleja la calidad de mi trabajo. AXIS entendió mi visión y la materializó perfectamente.',
      result: 'Proyectos de mayor envergadura',
      rating: 5
    }
  ];

  const trustBadges = [
    { icon: Award, label: '100+ Marcas creadas' },
    { icon: Shield, label: 'Garantía de satisfacción' },
    { icon: CheckCircle, label: 'Metodología probada' },
  ];

  return (
    <section id="testimonios" className="relative min-h-screen bg-[#0a0e14] py-32 px-8 overflow-hidden">
      <div className="max-w-7xl mx-auto relative z-10">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.8 }}
        >
          <div className="inline-block mb-6">
            <div className="w-16 h-px bg-[#00d9ff] mb-4 mx-auto" />
            <p className="text-sm uppercase tracking-[0.3em] text-[#00d9ff]/80 mb-4">
              TESTIMONIOS
            </p>
            <div className="w-16 h-px bg-[#00d9ff] mx-auto" />
          </div>
          <h2 className="text-5xl md:text-6xl font-bold text-white mb-6 leading-tight">
            Historias de <span className="text-[#00d9ff]">Transformación</span>
          </h2>
          <p className="text-lg text-white/60 font-light max-w-2xl mx-auto">
            Profesionales que construyeron <span className="text-[#00d9ff] font-medium">marcas</span> de <span className="text-[#00d9ff] font-medium">alto impacto</span>.<br />
            Resultados reales, medibles y sostenibles.
          </p>
        </motion.div>

        <motion.div
          className="flex flex-wrap justify-center gap-8 mb-20"
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ delay: 0.2, duration: 0.7 }}
        >
          {trustBadges.map((badge, i) => (
            <motion.div
              key={i}
              className="flex items-center gap-3 bg-white/5 border border-[#00d9ff]/20 px-6 py-3 backdrop-blur-sm hover:border-[#00d9ff]/50 transition-colors"
              whileHover={{ scale: 1.05 }}
            >
              <badge.icon className="w-5 h-5 text-[#00d9ff]" />
              <span className="text-white/80 text-sm font-light tracking-wide">{badge.label}</span>
            </motion.div>
          ))}
        </motion.div>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
          {testimonials.map((testimonial, i) => (
            <motion.div
              key={i}
              className="relative bg-white/5 backdrop-blur-sm border border-white/10 p-10 group hover:border-[#00d9ff]/60 transition-all duration-500"
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.15, duration: 0.6 }}
              whileHover={{ y: -8 }}
            >
              <div className="flex gap-1 mb-6">
                {[...Array(testimonial.rating)].map((_, starIdx) => (
                  <Star key={starIdx} className="w-5 h-5 fill-[#00d9ff] text-[#00d9ff]" />
                ))}
              </div>

              <div className="mb-6">
                <Quote className="w-10 h-10 text-[#00d9ff]/30" />
              </div>

              <p className="text-white text-lg mb-8 font-light leading-relaxed italic">
                "{testimonial.quote}"
              </p>

              <div className="inline-block bg-[#00d9ff]/20 border border-[#00d9ff]/40 text-[#00d9ff] px-4 py-2 text-xs tracking-wider mb-8">
                {testimonial.result}
              </div>

              <div className="flex items-center gap-4 border-t border-white/10 pt-6">
                <div className="w-14 h-14 rounded-full overflow-hidden bg-[#00d9ff]/10 border border-[#00d9ff]/30">
                  <img src={testimonial.image} alt={testimonial.name} className="w-full h-full object-cover" />
                </div>
                <div>
                  <p className="font-medium text-white">{testimonial.name}</p>
                  <p className="text-sm text-white/60 font-light">{testimonial.role}</p>
                </div>
              </div>

              <div className="absolute left-0 top-0 w-1 h-0 bg-[#00d9ff] group-hover:h-full transition-all duration-500" />
            </motion.div>
          ))}
        </div>

        <motion.div
          className="text-center mt-20 pt-16 border-t border-white/10"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ delay: 0.5, duration: 0.8 }}
        >
          <p className="text-xl text-white/70 font-light max-w-2xl mx-auto">
            ¿Listo para escribir tu propia historia de transformación?
          </p>
        </motion.div>
      </div>
    </section>
  );
}

// ============================================
// src/app/components/ProcessSection.tsx
// ============================================
import { motion } from 'motion/react';

export function ProcessSection() {
  const steps = [
    {
      number: '01',
      title: 'Cimientos',
      subtitle: 'Semanas 1-4',
      phase: 'ESTRATEGIA',
      description: 'Análisis profundo de tu situación actual.<br />Definimos <span class="text-[#00d9ff] font-medium">posicionamiento</span> y propuesta de valor única.',
      deliverables: ['Brand audit completo', 'Análisis competitivo', 'Messaging framework']
    },
    {
      number: '02',
      title: 'Construcción',
      subtitle: 'Semanas 5-9',
      phase: 'IDENTIDAD',
      description: 'Creamos tu <span class="text-[#00d9ff] font-medium">identidad visual</span> completa.<br />Logo, paleta, tipografía y sistema visual coherente.',
      deliverables: ['Visual identity', 'Brand guidelines', 'Templates pack']
    },
    {
      number: '03',
      title: 'Crecimiento',
      subtitle: 'Semanas 10-12',
      phase: 'IMPLEMENTACIÓN',
      description: 'Lanzamiento estratégico y optimización.<br />Acompañamiento continuo para mantener el rumbo.',
      deliverables: ['Launch strategy', 'Content calendar', 'Ongoing support']
    }
  ];

  return (
    <section id="proceso" className="relative min-h-screen bg-[#0a0e14] text-white py-32 px-8 overflow-hidden">
      <div className="absolute left-4 md:left-10 top-1/3 w-px h-48 bg-gradient-to-b from-transparent via-[#00d9ff]/20 to-transparent" />
      <div className="absolute right-4 md:right-10 top-2/3 w-px h-48 bg-gradient-to-b from-transparent via-[#00d9ff]/20 to-transparent" />

      <div className="relative z-10 max-w-7xl mx-auto">
        <motion.div
          className="mb-32 text-center"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.8 }}
        >
          <div className="inline-block mb-6">
            <div className="w-16 h-px bg-white/50 mb-4 mx-auto" />
            <p className="text-sm uppercase tracking-[0.3em] text-white/60 mb-4">
              NUESTRO PROCESO
            </p>
            <div className="w-16 h-px bg-white/50 mx-auto" />
          </div>
          <h2 className="text-5xl md:text-6xl font-bold mb-6 leading-tight">
            El Proceso: 12 Semanas
          </h2>
          <p className="text-xl text-white/70 font-light max-w-3xl mx-auto leading-relaxed">
            Metodología probada en 3 fases.<br />
            Cimientos → Construcción → Crecimiento.
          </p>
        </motion.div>

        <div className="relative">
          <div className="hidden lg:block absolute left-1/2 top-0 bottom-0 w-px bg-white/20 -translate-x-1/2" />

          <div className="space-y-32">
            {steps.map((step, i) => (
              <motion.div
                key={i}
                className="relative"
                initial={{ opacity: 0, y: 50 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: i * 0.2, duration: 0.8 }}
              >
                <div className={`grid grid-cols-1 lg:grid-cols-2 gap-16 items-center ${i % 2 === 0 ? '' : 'lg:grid-flow-dense'}`}>
                  <div className={`${i % 2 === 0 ? 'lg:text-right lg:pr-16' : 'lg:col-start-2 lg:pl-16'}`}>
                    <motion.div
                      className={`inline-block ${i % 2 === 0 ? 'lg:ml-auto text-left lg:text-right' : 'text-left'}`}
                      whileHover={{ scale: 1.02 }}
                    >
                      <div className="inline-block bg-[#00d9ff]/20 border border-[#00d9ff]/40 text-[#00d9ff] px-4 py-1 text-xs tracking-[0.2em] mb-4">
                        {step.phase}
                      </div>

                      <div className="mb-6">
                        <h3 className="text-4xl md:text-5xl font-bold mb-2 tracking-tight">
                          {step.title}
                        </h3>
                        <p className="text-white/50 text-sm tracking-wider uppercase">
                          {step.subtitle}
                        </p>
                      </div>

                      <p
                        className="text-lg text-white/70 font-light leading-relaxed mb-6 max-w-md"
                        dangerouslySetInnerHTML={{ __html: step.description }}
                      />

                      <div className={`space-y-2 ${i % 2 === 0 ? 'lg:flex lg:flex-col lg:items-end' : ''}`}>
                        <p className="text-xs uppercase tracking-wider text-white/40 mb-3">
                          Entregables:
                        </p>
                        {step.deliverables.map((item, idx) => (
                          <div key={idx} className="flex items-center gap-3">
                            {i % 2 === 0 && (
                              <span className="hidden lg:block text-white/60 font-light text-sm">{item}</span>
                            )}
                            <div className="w-2 h-2 bg-white/40" />
                            {(i % 2 !== 0 || window.innerWidth < 1024) && (
                              <span className="lg:hidden text-white/60 font-light text-sm">{item}</span>
                            )}
                            {i % 2 !== 0 && (
                              <span className="hidden lg:block text-white/60 font-light text-sm">{item}</span>
                            )}
                          </div>
                        ))}
                      </div>
                    </motion.div>
                  </div>

                  <div className={`hidden lg:flex items-center justify-center ${i % 2 === 0 ? 'lg:col-start-2' : 'lg:col-start-1'}`}>
                    <motion.div
                      className="relative"
                      initial={{ scale: 0 }}
                      whileInView={{ scale: 1 }}
                      viewport={{ once: true }}
                      transition={{ delay: i * 0.2 + 0.5, duration: 0.6, type: "spring" }}
                    >
                      <motion.div
                        className="w-20 h-20 border-2 border-white/40 rounded-full flex items-center justify-center"
                        animate={{ scale: [1, 1.1, 1] }}
                        transition={{ duration: 2, repeat: Infinity, delay: i * 0.5 }}
                      >
                        <div className="w-4 h-4 bg-white rounded-full" />
                      </motion.div>

                      <motion.div
                        className="absolute inset-0 border-2 border-white rounded-full"
                        animate={{ scale: [1, 2], opacity: [0.5, 0] }}
                        transition={{ duration: 2, repeat: Infinity, delay: i * 0.5 }}
                      />
                    </motion.div>
                  </div>
                </div>
              </motion.div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
}

// ============================================
// src/app/components/CTASection.tsx
// ============================================
import { motion } from 'motion/react';
import { Check } from 'lucide-react';
import { AxisLogo } from './AxisLogo';

export function CTASection() {
  const benefits = [
    'Diagnóstico completo de tu <span class="text-[#00d9ff] font-medium">marca</span> actual',
    '<span class="text-[#00d9ff] font-medium">Estrategia</span> personalizada de posicionamiento',
    '<span class="text-[#00d9ff] font-medium">Identidad visual</span> profesional',
    'Sistema de contenido estructurado',
    'Acompañamiento por 12 semanas',
    'Garantía de satisfacción'
  ];

  return (
    <section className="relative min-h-screen bg-[#0a0e14] py-32 px-8 overflow-hidden">
      <div className="absolute inset-0 opacity-5">
        <div className="w-full h-full" style={{
          backgroundImage: `repeating-linear-gradient(0deg, transparent, transparent 50px, white 50px, white 51px), repeating-linear-gradient(90deg, transparent, transparent 50px, white 50px, white 51px)`
        }} />
      </div>

      <div className="absolute top-24 left-8 md:left-16 w-px h-40 bg-gradient-to-b from-transparent via-[#00d9ff]/20 to-transparent" />
      <div className="absolute bottom-24 right-8 md:right-16 w-px h-40 bg-gradient-to-b from-transparent via-[#00d9ff]/20 to-transparent" />

      <motion.div
        className="absolute top-20 left-20 w-64 h-64 border border-white/10 rounded-full"
        animate={{ scale: [1, 1.2, 1], rotate: [0, 90, 0] }}
        transition={{ duration: 15, repeat: Infinity, ease: "linear" }}
      />

      <motion.div
        className="absolute bottom-20 right-20 w-96 h-96 border border-white/10 rounded-full"
        animate={{ scale: [1, 1.1, 1], rotate: [0, -90, 0] }}
        transition={{ duration: 20, repeat: Infinity, ease: "linear" }}
      />

      <div className="max-w-6xl mx-auto relative z-10">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
          <motion.div
            initial={{ opacity: 0, x: -50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8 }}
          >
            <div className="mb-8">
              <div className="w-16 h-px bg-white/50 mb-6" />
              <p className="text-sm uppercase tracking-[0.3em] text-white/60 mb-6">
                PROGRAMA COMPLETO
              </p>
            </div>

            <h2 className="text-5xl md:text-6xl font-bold text-white mb-6 leading-tight">
              Construye tu eje<br />
              en 12 semanas
            </h2>

            <p className="text-xl text-white/80 mb-12 font-light leading-relaxed">
              <span className="text-[#00d9ff] font-medium">Transformación</span> de marca personal intensiva.<br />
              Claridad, <span className="text-[#00d9ff] font-medium">diferenciación</span> y resultados medibles.
            </p>

            <div className="space-y-4">
              {benefits.map((benefit, i) => (
                <motion.div
                  key={i}
                  className="flex items-start gap-4"
                  initial={{ opacity: 0, x: -20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.1, duration: 0.5 }}
                >
                  <div className="mt-1 flex-shrink-0">
                    <div className="w-6 h-6 border border-white/40 flex items-center justify-center">
                      <Check className="w-4 h-4 text-white" strokeWidth={2} />
                    </div>
                  </div>
                  <p className="text-white/80 font-light" dangerouslySetInnerHTML={{ __html: benefit }} />
                </motion.div>
              ))}
            </div>
          </motion.div>

          <motion.div
            className="relative"
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8, delay: 0.2 }}
          >
            <div className="relative">
              <div className="relative w-full aspect-square max-w-md mx-auto">
                <motion.div
                  className="absolute left-1/2 top-0 bottom-0 w-px bg-white/40"
                  initial={{ scaleY: 0 }}
                  whileInView={{ scaleY: 1 }}
                  viewport={{ once: true }}
                  transition={{ duration: 1.5, ease: "easeOut" }}
                />

                <motion.div
                  className="absolute top-1/2 left-0 right-0 h-px bg-white/40"
                  initial={{ scaleX: 0 }}
                  whileInView={{ scaleX: 1 }}
                  viewport={{ once: true }}
                  transition={{ duration: 1.5, ease: "easeOut", delay: 0.2 }}
                />

                {[
                  { top: '0', left: '50%' },
                  { top: '50%', right: '0' },
                  { bottom: '0', left: '50%' },
                  { top: '50%', left: '0' }
                ].map((pos, i) => (
                  <motion.div
                    key={i}
                    className="absolute w-3 h-3 bg-white rounded-full -translate-x-1/2 -translate-y-1/2"
                    style={pos}
                    initial={{ scale: 0 }}
                    whileInView={{ scale: 1 }}
                    viewport={{ once: true }}
                    transition={{ delay: 0.5 + i * 0.1, duration: 0.5 }}
                  >
                    <motion.div
                      className="w-full h-full bg-white rounded-full"
                      animate={{ scale: [1, 1.5, 1], opacity: [1, 0.5, 1] }}
                      transition={{ duration: 2, repeat: Infinity, delay: i * 0.5 }}
                    />
                  </motion.div>
                ))}

                {[...Array(3)].map((_, i) => (
                  <motion.div
                    key={i}
                    className="absolute inset-0 border border-white/20 rounded-full"
                    style={{ margin: `${i * 15}%` }}
                    animate={{ rotate: i % 2 === 0 ? 360 : -360 }}
                    transition={{ duration: 20 + i * 5, repeat: Infinity, ease: "linear" }}
                  />
                ))}

                <motion.div
                  className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"
                  initial={{ opacity: 0, scale: 0 }}
                  whileInView={{ opacity: 1, scale: 1 }}
                  viewport={{ once: true }}
                  transition={{ delay: 1, duration: 1, type: "spring" }}
                >
                  <AxisLogo className="w-32 h-auto" />
                </motion.div>
              </div>
            </div>
          </motion.div>
        </div>
      </div>
    </section>
  );
}

// ============================================
// src/app/components/Footer.tsx
// ============================================
import { motion } from 'motion/react';
import { Mail, Phone, Instagram } from 'lucide-react';
import { AxisLogo } from './AxisLogo';

export function Footer() {
  return (
    <footer className="relative bg-[#0a0e14] text-white py-20 px-8 border-t border-[#00d9ff]/20">
      <div className="max-w-7xl mx-auto">
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.6 }}
          >
            <div className="mb-6">
              <AxisLogo className="w-24 h-auto mb-4" />
              <div className="w-12 h-px bg-white/30" />
            </div>
            <p className="text-white/60 font-light text-sm leading-relaxed">
              Branding personal premium para profesionales que buscan claridad y dirección.
            </p>
          </motion.div>

          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            transition={{ delay: 0.1, duration: 0.6 }}
          >
            <h4 className="text-sm uppercase tracking-[0.2em] text-white/80 mb-6 font-medium">
              Servicios
            </h4>
            <ul className="space-y-3">
              {['Branding Personal', 'Estrategia de Marca', 'Identidad Visual', 'Dirección Creativa', 'Consultoría'].map((item, i) => (
                <li key={i}>
                  <a href="#" className="text-white/60 hover:text-white transition-colors text-sm font-light">
                    {item}
                  </a>
                </li>
              ))}
            </ul>
          </motion.div>

          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            transition={{ delay: 0.2, duration: 0.6 }}
          >
            <h4 className="text-sm uppercase tracking-[0.2em] text-white/80 mb-6 font-medium">
              Compañía
            </h4>
            <ul className="space-y-3">
              {['Sobre Nosotros', 'Proceso', 'Casos de Éxito', 'Blog', 'Contacto'].map((item, i) => (
                <li key={i}>
                  <a href="#" className="text-white/60 hover:text-white transition-colors text-sm font-light">
                    {item}
                  </a>
                </li>
              ))}
            </ul>
          </motion.div>

          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            transition={{ delay: 0.3, duration: 0.6 }}
          >
            <h4 className="text-sm uppercase tracking-[0.2em] text-white/80 mb-6 font-medium">
              Contacto
            </h4>
            <ul className="space-y-4 mb-6">
              <li>
                <a href="mailto:Axissas731@gmail.com" className="flex items-center gap-3 text-white/60 hover:text-[#00d9ff] transition-colors text-sm font-light">
                  <Mail className="w-4 h-4" />
                  Axissas731@gmail.com
                </a>
              </li>
              <li>
                <a href="tel:+573229061846" className="flex items-center gap-3 text-white/60 hover:text-[#00d9ff] transition-colors text-sm font-light">
                  <Phone className="w-4 h-4" />
                  +57 322 906 1846
                </a>
              </li>
            </ul>

            <motion.a
              href="https://calendly.com/axis-branding/diagnostico"
              target="_blank"
              rel="noopener noreferrer"
              className="inline-block border border-[#00d9ff]/40 text-[#00d9ff] px-6 py-3 text-sm tracking-wider hover:bg-[#00d9ff]/10 hover:border-[#00d9ff] transition-all mb-6"
              whileHover={{ scale: 1.02 }}
              whileTap={{ scale: 0.98 }}
            >
              Iniciar conversación
            </motion.a>

            <div className="flex gap-4">
              <motion.a
                href="https://instagram.com/axis.sas"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="Instagram"
                className="w-11 h-11 border border-[#00d9ff]/20 flex items-center justify-center hover:bg-[#00d9ff]/10 hover:border-[#00d9ff] transition-all"
                whileHover={{ scale: 1.08 }}
                whileTap={{ scale: 0.95 }}
              >
                <Instagram className="w-4 h-4 text-white/60 hover:text-[#00d9ff]" />
              </motion.a>
            </div>
          </motion.div>
        </div>

        <motion.div
          className="border-t border-white/10 pt-8"
          initial={{ opacity: 0 }}
          whileInView={{ opacity: 1 }}
          viewport={{ once: true }}
          transition={{ delay: 0.4, duration: 0.6 }}
        >
          <div className="flex flex-col md:flex-row justify-between items-center gap-6">
            <div className="text-sm text-white/40 font-light">
              © 2026 AXIS Studio. Todos los derechos reservados.
            </div>
            
            <div className="flex gap-8 text-sm text-white/40 font-light">
              <a href="/privacidad" className="hover:text-[#00d9ff] hover:underline transition-all">Privacidad</a>
              <a href="/terminos" className="hover:text-[#00d9ff] hover:underline transition-all">Términos</a>
              <a href="/cookies" className="hover:text-[#00d9ff] hover:underline transition-all">Cookies</a>
            </div>
          </div>
        </motion.div>
      </div>
    </footer>
  );
}

// ============================================
// src/app/components/StickyWhatsAppCTA.tsx
// ============================================
import { motion, useScroll } from 'motion/react';
import { useState, useEffect } from 'react';

export function StickyWhatsAppCTA() {
  const [isVisible, setIsVisible] = useState(false);
  const { scrollYProgress } = useScroll();

  useEffect(() => {
    const timer = setTimeout(() => {
      setIsVisible(true);
    }, 3000);

    const unsubscribe = scrollYProgress.on('change', (latest) => {
      if (latest > 0.3) {
        setIsVisible(true);
      }
    });

    return () => {
      clearTimeout(timer);
      unsubscribe();
    };
  }, [scrollYProgress]);

  const whatsappMessage = encodeURIComponent("Hola, quiero construir el eje de mi marca personal");
  const whatsappURL = `https://wa.me/573229061846?text=${whatsappMessage}`;

  if (!isVisible) return null;

  return (
    <>
      <motion.a
        href={whatsappURL}
        target="_blank"
        rel="noopener noreferrer"
        className="hidden md:flex fixed bottom-6 right-6 bg-[#00d9ff] w-16 h-16 items-center justify-center rounded-full z-50 shadow-[0_4px_20px_rgba(0,217,255,0.4)] hover:bg-[#0a0e14] hover:border-2 hover:border-[#00d9ff] transition-all duration-300 group"
        initial={{ opacity: 0, y: 100 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: 100 }}
        whileHover={{ y: -4, boxShadow: '0 6px 30px rgba(0, 217, 255, 0.6)' }}
        whileTap={{ scale: 0.95 }}
        aria-label="Contactar por WhatsApp"
      >
        <svg className="w-7 h-7 text-[#0a0e14] group-hover:text-[#00d9ff]" viewBox="0 0 24 24" fill="currentColor">
          <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
        </svg>
      </motion.a>

      <motion.a
        href={whatsappURL}
        target="_blank"
        rel="noopener noreferrer"
        className="md:hidden fixed bottom-4 right-4 bg-[#00d9ff] w-14 h-14 flex items-center justify-center rounded-full z-50 shadow-[0_4px_20px_rgba(0,217,255,0.4)] active:bg-[#0a0e14] active:border-2 active:border-[#00d9ff] transition-all duration-300"
        initial={{ opacity: 0, y: 100 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: 100 }}
        whileTap={{ scale: 0.98 }}
        aria-label="Contactar por WhatsApp"
      >
        <svg className="w-6 h-6 text-[#0a0e14]" viewBox="0 0 24 24" fill="currentColor">
          <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
        </svg>
      </motion.a>
    </>
  );
}
