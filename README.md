https://sites.google.com/iems.edu.mx/entre-canales-y-flores-gua-y-t?usp=sharing


# entre-canales-y-flores
Turismo Inteligente Xochimilco

<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Entre Canales y Flores | Cómo llegar a Xochimilco y Tours Oficiales 2026</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        mexicanPink: {
                            50: '#fdf2f8',
                            100: '#fce7f3',
                            500: '#ec4899',
                            600: '#E4007C', // Rosa Mexicano Oficial
                            700: '#be185d',
                            800: '#9d174d',
                        },
                        xochiTeal: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            500: '#14b8a6',
                            600: '#0D9488', // Turquesa / Esmeralda
                            700: '#0f766e',
                            800: '#115e59',
                        },
                        whatsapp: {
                            500: '#25D366',
                            600: '#128C7E',
                            700: '#075E54'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-[#FAFAFA] text-slate-800 antialiased selection:bg-mexicanPink-600 selection:text-white">

    <!-- 1. BARRA DE NAVEGACIÓN SUPERIOR -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-[1150px] mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logotipo Entre Canales y Flores -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-tr from-mexicanPink-600 via-pink-500 to-xochiTeal-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
                        <!-- Icono SVG Flor Chinampera / Trajinera -->
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3c.132 0 .263 0 .393 0a7.5 7.5 0 0 0 7.92 12.446a9 9 0 1 1 -8.313 -12.454z"/>
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 4a2 2 0 0 0 2 2a2 2 0 0 0 -2 2a2 2 0 0 0 -2 -2a2 2 0 0 0 2 -2"/>
                        </svg>
                    </div>
                    <div>
                        <span class="font-display font-extrabold text-lg sm:text-xl tracking-tight text-slate-900 block leading-none">
                            Entre <span class="text-mexicanPink-600">Canales</span> y <span class="text-xochiTeal-600">Flores</span>
                        </span>
                        <span class="text-[11px] font-semibold text-slate-500 tracking-wider uppercase block mt-0.5">Guía Turística Xochimilco CDMX</span>
                    </div>
                </a>

                <!-- Navegación Rápida Desktop -->
                <nav class="hidden lg:flex items-center space-x-5">
                    <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-xochiTeal-700 hover:text-xochiTeal-600 transition-colors flex items-center gap-1">
                        <span>🗺️ Mapa Interactivo</span>
                    </a>
                    <a href="#tres-rutas" class="text-sm font-semibold text-slate-600 hover:text-mexicanPink-600 transition-colors">3 Rutas</a>
                    <a href="#como-llegar" class="text-sm font-semibold text-slate-600 hover:text-mexicanPink-600 transition-colors">Cómo llegar</a>
                    <a href="#presupuesto-precios" class="text-sm font-semibold text-slate-600 hover:text-mexicanPink-600 transition-colors">Presupuesto</a>
                    <a href="#eventos-anuales" class="text-sm font-semibold text-slate-600 hover:text-mexicanPink-600 transition-colors flex items-center gap-1">
                        <span>Eventos 2026</span>
                        <span class="w-1.5 h-1.5 rounded-full bg-mexicanPink-600"></span>
                    </a>
                    <a href="#embarcaderos" class="text-sm font-semibold text-slate-600 hover:text-mexicanPink-600 transition-colors">Embarcaderos</a>
                </nav>

                <!-- Botón Mapa Interactivo Superior, Asistente y Menú Móvil -->
                <div class="flex items-center gap-2">
                    <button type="button" onclick="openAssistant()" class="hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2.5 text-xs font-extrabold text-whatsapp-700 bg-emerald-50 hover:bg-emerald-100 border border-emerald-300 rounded-xl shadow-sm transition-all">
                        <span class="w-2 h-2 rounded-full bg-whatsapp-500 animate-pulse"></span>
                        <span>Asistente de Rutas</span>
                    </button>
                    <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 sm:px-4 py-2.5 text-xs font-extrabold text-white bg-gradient-to-r from-[#14532D] to-xochiTeal-600 hover:opacity-95 border border-amber-400/80 rounded-xl shadow-sm transition-all">
                        <svg class="w-4 h-4 text-amber-300 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/>
                        </svg>
                        <span>Mapa Interactivo</span>
                    </a>
                    <button id="mobile-menu-btn" aria-label="Abrir menú" class="lg:hidden p-2.5 rounded-xl text-slate-600 hover:bg-slate-100 focus:outline-none">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Menú Desplegable Móvil -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-slate-100 px-4 pt-2 pb-6 space-y-2 shadow-lg">
            <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="block px-3 py-2.5 rounded-lg text-base font-extrabold text-white bg-gradient-to-r from-[#14532D] to-xochiTeal-600">🗺️ Abrir Mapa Interactivo</a>
            <button type="button" onclick="openAssistant()" class="w-full text-left block px-3 py-2.5 rounded-lg text-base font-extrabold text-whatsapp-700 bg-emerald-50 border border-emerald-200">🤖 Abrir Asistente de Rutas y Saturación</button>
            <a href="#tres-rutas" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-mexicanPink-600 bg-mexicanPink-50/70">🧭 Las 3 Rutas Optimizadas</a>
            <a href="#como-llegar" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">Cómo llegar</a>
            <a href="#embarcaderos" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">Embarcaderos</a>
            <a href="#presupuesto-precios" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">🌮 Presupuesto y Efectivo</a>
            <a href="#eventos-anuales" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">📅 Eventos 2026 (Ene – Dic)</a>
            <a href="#tarifas-consejos" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">Tarifas Oficiales</a>
            <a href="#faq" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-slate-700 hover:bg-mexicanPink-50 hover:text-mexicanPink-600">Preguntas Frecuentes</a>
            <a href="#contacto" class="block px-3 py-2.5 rounded-lg text-base font-semibold text-xochiTeal-700 hover:bg-xochiTeal-50">Contacto Directo</a>
        </div>
    </header>

    <!-- 2. SECCIÓN HERO BANNER -->
    <section class="relative overflow-hidden bg-slate-900 text-white">
        <!-- Imagen de fondo con fallback y degradado vibrante -->
        <div class="absolute inset-0">
            <img src="https://images.unsplash.com/photo-1585464231875-d9ef1f5ad396?auto=format&fit=crop&w=1920&q=80" 
                 onerror="this.src='https://placehold.co/1920x800/0f766e/ffffff?text=Entre+Canales+y+Flores+Xochimilco'" 
                 alt="Trajineras coloridas en los canales de Xochimilco, Ciudad de México" 
                 class="w-full h-full object-cover opacity-35">
            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/95 via-xochiTeal-900/85 to-mexicanPink-900/75"></div>
        </div>

        <div class="relative max-w-[1150px] mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24">
            <!-- Breadcrumbs -->
            <nav class="flex items-center space-x-2 text-xs sm:text-sm text-xochiTeal-100 mb-5 font-medium">
                <a href="#" class="hover:text-white transition">Inicio</a>
                <span>/</span>
                <a href="#eventos-anuales" class="hover:text-white transition">Guía Xochimilco</a>
                <span>/</span>
                <span class="text-amber-300 font-semibold">Cómo llegar y Calendario Cultural</span>
            </nav>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-8">
                    <!-- Badge Oficial 2026 -->
                    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-xs sm:text-sm font-bold mb-5">
                        <span class="w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
                        Guía Oficial 2026 • Xochimilco, CDMX
                    </div>
                    
                    <h1 class="font-display font-extrabold text-3xl sm:text-5xl lg:text-[3.35rem] tracking-tight leading-[1.15] mb-5">
                        Cómo llegar a Xochimilco y vivir la magia de <span class="text-transparent bg-clip-text bg-gradient-to-r from-pink-400 via-amber-300 to-teal-300">Entre Canales y Flores</span>
                    </h1>
                    
                    <p class="text-base sm:text-lg text-slate-200 leading-relaxed mb-8 max-w-2xl">
                        La guía definitiva paso a paso para llegar desde cualquier punto de la Ciudad de México en Metro, Tren Ligero, Uber o auto propio. Explora nuestras 3 rutas optimizadas, compara embarcaderos, calcula tu efectivo y descubre las festividades tradicionales mes con mes.
                    </p>

                    <div class="flex flex-wrap gap-3.5">
                        <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-sm sm:text-base font-extrabold text-slate-950 bg-gradient-to-r from-amber-300 via-amber-400 to-yellow-300 hover:brightness-105 rounded-2xl shadow-xl shadow-amber-500/20 transition-all">
                            <svg class="w-5 h-5 mr-2 text-[#14532D]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/>
                            </svg>
                            Abrir Mapa Interactivo
                        </a>
                        <a href="#tres-rutas" class="inline-flex items-center justify-center px-6 py-3.5 text-sm sm:text-base font-bold text-white bg-white/15 hover:bg-white/25 border border-white/30 backdrop-blur-sm rounded-2xl shadow-lg transition-all">
                            <span>🧭 Explorar las 3 Rutas</span>
                        </a>
                        <button type="button" onclick="openAssistant()" class="inline-flex items-center justify-center px-5 py-3.5 text-sm sm:text-base font-bold text-white bg-whatsapp-600/90 hover:bg-whatsapp-500 border border-emerald-300/40 rounded-2xl shadow-lg transition-all">
                            <span>🤖 Consultar Saturación y Ruta</span>
                        </button>
                    </div>
                </div>

                <!-- Tarjeta Visual Destacada en Hero -->
                <div class="hidden lg:block lg:col-span-4">
                    <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-3xl p-5 shadow-2xl">
                        <div class="relative rounded-2xl overflow-hidden h-48 mb-4">
                            <img src="https://images.unsplash.com/photo-1518105779142-d975f22f1b0a?auto=format&fit=crop&w=800&q=80" 
                                 onerror="this.src='https://placehold.co/600x400/E4007C/ffffff?text=Trajineras+Xochimilco'" 
                                 alt="Trajineras en Xochimilco" class="w-full h-full object-cover">
                            <span class="absolute top-3 right-3 bg-mexicanPink-600 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
                                Patrimonio UNESCO
                            </span>
                        </div>
                        <div class="flex items-center justify-between text-xs text-slate-200">
                            <span>📍 Embarcadero Nuevo Nativitas & Cuemanco</span>
                            <span class="text-amber-300 font-bold">★ 4.9/5</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- BARRA DE NAVEGACIÓN INTERNA RÁPIDA -->
    <div class="bg-white border-b border-slate-200 shadow-sm">
        <div class="max-w-[1150px] mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center gap-3 overflow-x-auto text-xs sm:text-sm font-semibold whitespace-nowrap">
            <span class="text-slate-400 uppercase tracking-wider text-[11px] font-bold">Índice rápido:</span>
            <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="px-3.5 py-1.5 rounded-full bg-[#14532D] text-amber-200 hover:opacity-90 transition font-bold">🗺️ Mapa Interactivo ↗</a>
            <a href="#tres-rutas" class="px-3.5 py-1.5 rounded-full bg-mexicanPink-600 text-white hover:bg-mexicanPink-700 transition font-bold">1. Las 3 Rutas</a>
            <a href="#como-llegar" class="px-3.5 py-1.5 rounded-full bg-mexicanPink-50 text-mexicanPink-700 hover:bg-mexicanPink-100 transition">2. Cómo llegar</a>
            <a href="#embarcaderos" class="px-3.5 py-1.5 rounded-full bg-xochiTeal-50 text-xochiTeal-700 hover:bg-xochiTeal-100 transition">3. Embarcaderos</a>
            <a href="#presupuesto-precios" class="px-3.5 py-1.5 rounded-full bg-orange-50 text-orange-800 hover:bg-orange-100 transition">4. Presupuesto y Efectivo</a>
            <a href="#eventos-anuales" class="px-3.5 py-1.5 rounded-full bg-pink-100 text-mexicanPink-800 hover:bg-pink-200 transition">5. Eventos 2026 (Ene–Dic)</a>
            <a href="#tarifas-consejos" class="px-3.5 py-1.5 rounded-full bg-amber-50 text-amber-800 hover:bg-amber-100 transition">6. Tarifas Oficiales</a>
            <a href="#faq" class="px-3.5 py-1.5 rounded-full bg-slate-100 text-slate-700 hover:bg-slate-200 transition">7. FAQ</a>
        </div>
    </div>

    <!-- 3. ESTRUCTURA EDITORIAL DE UNA SOLA COLUMNA CENTRADA (max-width 1150px) -->
    <main class="max-w-[1150px] mx-auto px-4 sm:px-6 lg:px-8 py-10 lg:py-14 space-y-16">

        <!-- Resumen de Datos Clave -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
            <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                <span class="text-xs font-bold text-xochiTeal-600 uppercase">Distancia</span>
                <p class="font-display font-extrabold text-lg text-slate-900 mt-1">28 km al Sur</p>
                <p class="text-xs text-slate-500">45–75 min desde Centro</p>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                <span class="text-xs font-bold text-mexicanPink-600 uppercase">Tarifa Oficial</span>
                <p class="font-display font-extrabold text-lg text-slate-900 mt-1">$750 MXN/hr</p>
                <p class="text-xs text-slate-500">Por lancha (hasta 18 pers.)</p>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                <span class="text-xs font-bold text-amber-600 uppercase">Horario Ideal</span>
                <p class="font-display font-extrabold text-lg text-slate-900 mt-1">10 AM – 4 PM</p>
                <p class="text-xs text-slate-500">6 AM para amaneceres</p>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
                <span class="text-xs font-bold text-emerald-600 uppercase">Transporte</span>
                <p class="font-display font-extrabold text-lg text-slate-900 mt-1">Desde $8 MXN</p>
                <p class="text-xs text-slate-500">Metro L2 + Tren Ligero</p>
            </div>
        </div>

        <!-- NUEVA SECCIÓN: LAS 3 RUTAS OPTIMIZADAS DE XOCHIMILCO -->
        <section id="tres-rutas" class="scroll-mt-24 space-y-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div>
                    <span class="inline-block px-3 py-1 rounded-full bg-[#14532D]/10 text-[#14532D] text-xs font-bold uppercase tracking-wider mb-2">Itinerarios Inteligentes • Radio 5.4 km</span>
                    <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                        Las 3 Rutas Optimizadas de Xochimilco
                    </h2>
                    <p class="text-slate-600 mt-2 text-sm sm:text-base max-w-2xl">
                        Diseñadas para evitar aglomeraciones en horas pico y aprovechar al máximo tu tiempo y presupuesto. Explora cada itinerario por día o ábrelo directamente en nuestro mapa interactivo.
                    </p>
                </div>
                <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl bg-[#14532D] hover:bg-[#0F3D21] text-white border-2 border-[#C59B27] text-xs sm:text-sm font-bold shadow-md transition shrink-0">
                    <span>🗺️ Ver las 3 rutas en el Mapa Interactivo</span>
                    <span>↗</span>
                </a>
            </div>

            <!-- Filtro Rápido por Perfil de Viajero -->
            <div class="flex flex-wrap items-center gap-2 bg-slate-200/80 p-1.5 rounded-2xl">
                <button type="button" onclick="filterRoutes('all')" id="route-filter-all" class="route-filter-btn active px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white text-mexicanPink-600 shadow-sm transition">
                    🧭 Ver las 3 Rutas
                </button>
                <button type="button" onclick="filterRoutes('family')" id="route-filter-family" class="route-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition">
                    👨‍👩‍👧‍👦 Aptas para Familia (con niños)
                </button>
                <button type="button" onclick="filterRoutes('adults')" id="route-filter-adults" class="route-filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition">
                    🍻 Ambiente Festivo / Amigos
                </button>
            </div>

            <!-- Cuadrícula de las 3 Rutas -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">

                <!-- RUTA 1: DÍA 1 · ECHAR RELAJO -->
                <article data-route-type="adults" class="route-plan-card bg-white rounded-3xl border-2 border-amber-300 shadow-sm hover:shadow-lg transition flex flex-col justify-between overflow-hidden">
                    <div>
                        <!-- Cabecera Ruta 1 -->
                        <div class="bg-gradient-to-r from-amber-600 to-orange-600 p-5 text-white">
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-extrabold uppercase tracking-wider">Ruta 1 · Día 1</span>
                                <span class="px-2.5 py-0.5 rounded-full bg-red-950/80 text-amber-200 text-[11px] font-bold">🔞 Solo adultos · No niños</span>
                            </div>
                            <h3 class="font-display font-extrabold text-xl">Día 1: Echar relajo</h3>
                            <p class="text-xs text-amber-100 mt-1">Ideal para grupos de amigos y parejas que buscan ambiente festivo, pulquerías y vida nocturna.</p>
                        </div>

                        <!-- Métricas de Ruta 1 -->
                        <div class="grid grid-cols-3 divide-x divide-slate-200 border-b border-slate-200 bg-amber-50/50 text-center py-3 px-2">
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Horario</span>
                                <strong class="text-xs font-extrabold text-slate-900">8 AM – 11 PM</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Distancia</span>
                                <strong class="text-xs font-extrabold text-slate-900">~4.0 km</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Gasto Est.</span>
                                <strong class="text-xs font-extrabold text-amber-700">$1,086 / pers.</strong>
                            </div>
                        </div>

                        <!-- Desvío Inteligente -->
                        <div class="mx-5 mt-4 p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-950">
                            <strong>⚡ Desvío inteligente:</strong> Evita <em>Calle del Mercado</em> en hora pico (90% saturación) desviando hacia <em>Pulque Bämby / La Botijona Pulcata</em>.
                        </div>

                        <!-- Paradas Numeradas -->
                        <ol class="p-5 space-y-3 text-xs sm:text-sm">
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-amber-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                                <div>
                                    <strong class="text-slate-900 block">Chinampa Onkali</strong>
                                    <span class="text-xs text-slate-500">8:00 AM – 10:15 AM · Recreación</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-amber-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                                <div>
                                    <strong class="text-slate-900 block">Embarcadero Nuevo Nativitas</strong>
                                    <span class="text-xs text-slate-500">10:30 AM – 1:15 PM · Embarcadero</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-amber-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                                <div>
                                    <strong class="text-slate-900 block">Carnitas San Marcos / Antojitos Doña Tere</strong>
                                    <span class="text-xs text-slate-500">1:30 PM – 4:30 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-amber-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">4</span>
                                <div>
                                    <strong class="text-slate-900 block">Pulque Bämby / La Botijona Pulcata</strong>
                                    <span class="text-xs text-slate-500">5:00 PM – 7:45 PM · Bebidas tradicionales</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-amber-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">5</span>
                                <div>
                                    <strong class="text-slate-900 block">Las Peceras Bar</strong>
                                    <span class="text-xs text-slate-500">8:00 PM – 11:00 PM · Vida nocturna</span>
                                </div>
                            </li>
                        </ol>
                    </div>

                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold transition shadow-sm">
                            <span>🗺️ Abrir Ruta 1 en Mapa Interactivo</span>
                        </a>
                    </div>
                </article>

                <!-- RUTA 2: DÍA 2 · CULTURAL Y GASTRONÓMICA -->
                <article data-route-type="family" class="route-plan-card bg-white rounded-3xl border-2 border-xochiTeal-300 shadow-sm hover:shadow-lg transition flex flex-col justify-between overflow-hidden">
                    <div>
                        <!-- Cabecera Ruta 2 -->
                        <div class="bg-gradient-to-r from-xochiTeal-700 to-xochiTeal-600 p-5 text-white">
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-extrabold uppercase tracking-wider">Ruta 2 · Día 2</span>
                                <span class="px-2.5 py-0.5 rounded-full bg-emerald-950/70 text-emerald-200 text-[11px] font-bold">👨‍👩‍👧‍👦 Apto para familias</span>
                            </div>
                            <h3 class="font-display font-extrabold text-xl">Día 2: Cultural y gastronómica</h3>
                            <p class="text-xs text-xochiTeal-100 mt-1">Patrimonio histórico, mercado tradicional, helados típicos y Museo Dolores Olmedo.</p>
                        </div>

                        <!-- Métricas de Ruta 2 -->
                        <div class="grid grid-cols-3 divide-x divide-slate-200 border-b border-slate-200 bg-xochiTeal-50/50 text-center py-3 px-2">
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Horario</span>
                                <strong class="text-xs font-extrabold text-slate-900">8 AM – 8 PM</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Distancia</span>
                                <strong class="text-xs font-extrabold text-slate-900">~11.8 km</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Gasto Est.</span>
                                <strong class="text-xs font-extrabold text-xochiTeal-700">$932 / pers.</strong>
                            </div>
                        </div>

                        <!-- Paradas Numeradas -->
                        <ol class="p-5 space-y-2.5 text-xs sm:text-sm">
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                                <div>
                                    <strong class="text-slate-900 block">Museo Arqueológico de Xochimilco</strong>
                                    <span class="text-xs text-slate-500">8:00 AM – 9:45 AM · Cultura</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                                <div>
                                    <strong class="text-slate-900 block">Catedral de San Bernardino de Siena</strong>
                                    <span class="text-xs text-slate-500">10:00 AM – 11:45 AM · Cultura</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                                <div>
                                    <strong class="text-slate-900 block">Mercado Principal / Pozolería Flor de Mayo</strong>
                                    <span class="text-xs text-slate-500">12:00 PM – 1:45 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">4</span>
                                <div>
                                    <strong class="text-slate-900 block">Helados La Reina / Mercado DALA</strong>
                                    <span class="text-xs text-slate-500">2:00 PM – 3:00 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">5</span>
                                <div>
                                    <strong class="text-slate-900 block">Museo Dolores Olmedo</strong>
                                    <span class="text-xs text-slate-500">3:30 PM – 5:30 PM · Cultura</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-xochiTeal-600 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">6</span>
                                <div>
                                    <strong class="text-slate-900 block">Tortas Los Pavitos / Rest. Carmelita</strong>
                                    <span class="text-xs text-slate-500">6:00 PM – 7:15 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-slate-500 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">7</span>
                                <div>
                                    <strong class="text-slate-900 block">Antro Iguanas Ranas <span class="text-[11px] font-normal text-slate-500">(opcional adultos)</span></strong>
                                    <span class="text-xs text-slate-500">7:25 PM – 8:00 PM · Vida nocturna</span>
                                </div>
                            </li>
                        </ol>
                    </div>

                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-xochiTeal-600 hover:bg-xochiTeal-700 text-white text-xs font-bold transition shadow-sm">
                            <span>🗺️ Abrir Ruta 2 en Mapa Interactivo</span>
                        </a>
                    </div>
                </article>

                <!-- RUTA 3: DÍA 3 · NATURALEZA Y RELAX -->
                <article data-route-type="family" class="route-plan-card bg-white rounded-3xl border-2 border-emerald-300 shadow-sm hover:shadow-lg transition flex flex-col justify-between overflow-hidden">
                    <div>
                        <!-- Cabecera Ruta 3 -->
                        <div class="bg-gradient-to-r from-[#14532D] to-emerald-700 p-5 text-white">
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-extrabold uppercase tracking-wider">Ruta 3 · Día 3</span>
                                <span class="px-2.5 py-0.5 rounded-full bg-emerald-950/70 text-emerald-200 text-[11px] font-bold">🌿 Ecoturismo & Familia</span>
                            </div>
                            <h3 class="font-display font-extrabold text-xl">Día 3: Naturaleza y relax</h3>
                            <p class="text-xs text-emerald-100 mt-1">Canales tranquilos, áreas verdes, kayak matutino y mercados de plantas ornamentales.</p>
                        </div>

                        <!-- Métricas de Ruta 3 -->
                        <div class="grid grid-cols-3 divide-x divide-slate-200 border-b border-slate-200 bg-emerald-50/50 text-center py-3 px-2">
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Horario</span>
                                <strong class="text-xs font-extrabold text-slate-900">8 AM – 8 PM</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Distancia</span>
                                <strong class="text-xs font-extrabold text-slate-900">~8.1 km</strong>
                            </div>
                            <div>
                                <span class="block text-[10px] font-bold text-slate-500 uppercase">Gasto Est.</span>
                                <strong class="text-xs font-extrabold text-emerald-800">$932 / pers.</strong>
                            </div>
                        </div>

                        <!-- Desvío Inteligente -->
                        <div class="mx-5 mt-4 p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-xs text-emerald-950">
                            <strong>🌿 Desvío inteligente:</strong> Evita <em>Bosque de Nativitas</em> en horario pico (80% saturación) redirigiendo vía <em>Rest. Los Manantiales</em>.
                        </div>

                        <!-- Paradas Numeradas -->
                        <ol class="p-5 space-y-2.5 text-xs sm:text-sm">
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                                <div>
                                    <strong class="text-slate-900 block">Pista Olímpica de Canotaje Virgilio Uribe</strong>
                                    <span class="text-xs text-slate-500">8:00 AM – 9:30 AM · Naturaleza</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                                <div>
                                    <strong class="text-slate-900 block">Parque Ecológico de Xochimilco</strong>
                                    <span class="text-xs text-slate-500">9:45 AM – 11:45 AM · Naturaleza</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                                <div>
                                    <strong class="text-slate-900 block">Cafetería El Monte Negro</strong>
                                    <span class="text-xs text-slate-500">12:00 PM – 1:45 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">4</span>
                                <div>
                                    <strong class="text-slate-900 block">Rest. Los Manantiales / Caldos La Gallina Ciega</strong>
                                    <span class="text-xs text-slate-500">2:15 PM – 4:15 PM · Gastronomía</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">5</span>
                                <div>
                                    <strong class="text-slate-900 block">Mercado de Plantas Madre Selva</strong>
                                    <span class="text-xs text-slate-500">4:30 PM – 6:15 PM · Naturaleza</span>
                                </div>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-6 h-6 rounded-full bg-[#14532D] text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">6</span>
                                <div>
                                    <strong class="text-slate-900 block">Ahuehuete El Sabino (Barrio San Juan)</strong>
                                    <span class="text-xs text-slate-500">6:30 PM – 8:00 PM · Naturaleza</span>
                                </div>
                            </li>
                        </ol>
                    </div>

                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-[#14532D] hover:bg-[#0F3D21] text-white text-xs font-bold transition shadow-sm">
                            <span>🗺️ Abrir Ruta 3 en Mapa Interactivo</span>
                        </a>
                    </div>
                </article>

            </div>
        </section>

        <!-- SECCIÓN: CÓMO LLEGAR A XOCHIMILCO (PESTAÑAS INTERACTIVAS) -->
        <section id="como-llegar" class="scroll-mt-24">
            <div class="mb-6">
                <span class="inline-block px-3 py-1 rounded-full bg-mexicanPink-100 text-mexicanPink-700 text-xs font-bold uppercase tracking-wider mb-2">Rutas y Transporte</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    ¿Cómo llegar a Xochimilco desde la CDMX?
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Elige tu medio de transporte favorito para conocer las indicaciones exactas, tiempos de traslado y costos actualizados a 2026:
                </p>
            </div>

            <!-- Botones de Pestañas -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 bg-slate-200/80 p-1.5 rounded-2xl mb-6" role="tablist">
                <button onclick="switchTransportTab('metro')" id="tab-metro" class="transport-tab active flex flex-col sm:flex-row items-center justify-center gap-2 py-3 px-3 rounded-xl text-xs sm:text-sm font-bold bg-white text-mexicanPink-600 shadow-sm transition-all">
                    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/></svg>
                    <span>1. Metro + Tren</span>
                </button>
                <button onclick="switchTransportTab('uber')" id="tab-uber" class="transport-tab flex flex-col sm:flex-row items-center justify-center gap-2 py-3 px-3 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                    <span>2. Uber / DiDi</span>
                </button>
                <button onclick="switchTransportTab('auto')" id="tab-auto" class="transport-tab flex flex-col sm:flex-row items-center justify-center gap-2 py-3 px-3 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17a2 2 0 11-4 0 2 2 0 014 0zM19 17a2 2 0 11-4 0 2 2 0 014 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16V6a1 1 0 00-1-1H4a1 1 0 00-1 1v10a1 1 0 001 1h1m8-1a1 1 0 01-1 1H9m4-1V8a1 1 0 011-1h2.586a1 1 0 01.707.293l3.414 3.414a1 1 0 01.293.707V16a1 1 0 01-1 1h-1m-6-1a1 1 0 001 1h1M5 17a2 2 0 104 0m-4 0a2 2 0 114 0m6 0a2 2 0 104 0m-4 0a2 2 0 114 0"/></svg>
                    <span>3. Auto Propio</span>
                </button>
                <button onclick="switchTransportTab('bus')" id="tab-bus" class="transport-tab flex flex-col sm:flex-row items-center justify-center gap-2 py-3 px-3 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                    <span>4. Transporte Público</span>
                </button>
            </div>

            <!-- Contenido de Pestañas -->
            <div class="bg-white rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-sm">
                
                <!-- Pestaña 1: Metro + Tren Ligero -->
                <div id="panel-metro" class="transport-panel space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
                        <div>
                            <span class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">Más Económico • Sin Tráfico</span>
                            <h3 class="font-display font-bold text-xl text-slate-900 mt-2">Metro Línea 2 (Azul) + Tren Ligero hasta Xochimilco</h3>
                        </div>
                        <div class="text-left sm:text-right">
                            <span class="block text-xs text-slate-500">Costo total por persona</span>
                            <span class="font-display font-extrabold text-2xl text-xochiTeal-600">$8 MXN</span>
                            <span class="block text-[11px] text-slate-400">(+ $15 MXN si compras Tarjeta MI)</span>
                        </div>
                    </div>

                    <ol class="space-y-4 text-slate-600 text-sm sm:text-base">
                        <li class="flex gap-3.5">
                            <span class="w-7 h-7 rounded-full bg-mexicanPink-600 text-white font-bold flex items-center justify-center shrink-0 text-sm">1</span>
                            <div>
                                <strong class="text-slate-900">Obtén tu Tarjeta de Movilidad Integrada (MI):</strong> Cómprala y recárgala en cualquier taquilla o máquina del Metro (necesitarás al menos $8 MXN por trayecto).
                            </div>
                        </li>
                        <li class="flex gap-3.5">
                            <span class="w-7 h-7 rounded-full bg-mexicanPink-600 text-white font-bold flex items-center justify-center shrink-0 text-sm">2</span>
                            <div>
                                <strong class="text-slate-900">Metro Línea 2 hasta Tasqueña ($5 MXN):</strong> Aborda la línea azul (desde estaciones céntricas como Bellas Artes, Zócalo o Pino Suárez) en dirección <em>Tasqueña</em> hasta la terminal sur. Tiempo aprox: 25-30 min.
                            </div>
                        </li>
                        <li class="flex gap-3.5">
                            <span class="w-7 h-7 rounded-full bg-mexicanPink-600 text-white font-bold flex items-center justify-center shrink-0 text-sm">3</span>
                            <div>
                                <strong class="text-slate-900">Transbordo al Tren Ligero hasta estación Xochimilco ($3 MXN):</strong> Sin salir del paradero, sigue los letreros amarillos hacia el Tren Ligero y viaja 16 estaciones hasta la terminal <strong>Xochimilco</strong> (aprox. 35 min).
                            </div>
                        </li>
                        <li class="flex gap-3.5">
                            <span class="w-7 h-7 rounded-full bg-mexicanPink-600 text-white font-bold flex items-center justify-center shrink-0 text-sm">4</span>
                            <div>
                                <strong class="text-slate-900">Llegada al Embarcadero:</strong> Al salir de la estación terminal puedes caminar 12 min al <em>Embarcadero Fernando Celada</em> o tomar un taxi de sitio ($50-$60 MXN) al <em>Embarcadero Nuevo Nativitas</em>.
                            </div>
                        </li>
                    </ol>
                </div>

                <!-- Pestaña 2: Uber / DiDi -->
                <div id="panel-uber" class="transport-panel hidden space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
                        <div>
                            <span class="px-3 py-1 rounded-full text-xs font-bold bg-xochiTeal-100 text-xochiTeal-800">Puerta a Puerta • Ideal Grupos</span>
                            <h3 class="font-display font-bold text-xl text-slate-900 mt-2">Viaje Directo en Uber o DiDi</h3>
                        </div>
                        <div class="text-left sm:text-right">
                            <span class="block text-xs text-slate-500">Tarifa estimada por auto</span>
                            <span class="font-display font-extrabold text-2xl text-xochiTeal-600">$220 – $360 MXN</span>
                            <span class="block text-[11px] text-slate-400">Tiempo: 45 a 75 minutos</span>
                        </div>
                    </div>

                    <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                        Es la opción más cómoda si viajas con amigos o familia. Para evitar confusiones o que promotores no autorizados detengan tu vehículo antes de llegar, ingresa <strong>exactamente</strong> uno de estos dos puntos en tu aplicación:
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="p-4 rounded-2xl bg-mexicanPink-50/70 border border-mexicanPink-200">
                            <span class="text-xs font-bold text-mexicanPink-700 uppercase">Destino 1 (Ambiente Festivo)</span>
                            <p class="font-display font-bold text-slate-900 text-base mt-1">📍 Embarcadero Nuevo Nativitas</p>
                            <p class="text-xs text-slate-600 mt-1">Calle Hermenegildo Galeana s/n, Xochimilco. Ideal para mariachis, comida y fiesta.</p>
                        </div>
                        <div class="p-4 rounded-2xl bg-xochiTeal-50/70 border border-xochiTeal-200">
                            <span class="text-xs font-bold text-xochiTeal-700 uppercase">Destino 2 (Naturaleza y Amanecer)</span>
                            <p class="font-display font-bold text-slate-900 text-base mt-1">📍 Embarcadero Cuemanco</p>
                            <p class="text-xs text-slate-600 mt-1">Periférico Sur s/n (junto a Pista Olímpica Virgilio Uribe). Zona ecológica y chinampas.</p>
                        </div>
                    </div>
                </div>

                <!-- Pestaña 3: Auto Propio -->
                <div id="panel-auto" class="transport-panel hidden space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
                        <div>
                            <span class="px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800">Total Flexibilidad</span>
                            <h3 class="font-display font-bold text-xl text-slate-900 mt-2">Llegar en Auto Particular</h3>
                        </div>
                        <div class="text-left sm:text-right">
                            <span class="block text-xs text-slate-500">Estacionamiento Oficial</span>
                            <span class="font-display font-extrabold text-2xl text-xochiTeal-600">$60 – $100 MXN</span>
                            <span class="block text-[11px] text-slate-400">Tarifa única por tiempo libre</span>
                        </div>
                    </div>

                    <div class="space-y-3 text-sm sm:text-base text-slate-600">
                        <p>
                            <strong class="text-slate-900">Ruta por Periférico Sur:</strong> Toma Anillo Periférico hacia el sur. Si vas a <em>Cuemanco</em>, toma la salida de Canal de Cuemanco / Muyuguarda. Si vas a <em>Nuevo Nativitas</em>, continúa hasta la Glorieta de Vaqueritos, incorpórate a Prol. División del Norte y sigue los señalamientos oficiales.
                        </p>
                        <p>
                            <strong class="text-slate-900">Ruta por Calzada de Tlalpan:</strong> Avanza hacia el sur pasando Estadio Azteca, toma Viaducto Tlalpan y sigue la desviación hacia Xochimilco Centro / Nuevo Nativitas.
                        </p>
                    </div>

                    <div class="bg-amber-50 border border-amber-200 rounded-xl p-4 text-xs sm:text-sm text-amber-900">
                        <strong>⚠️ Alerta de seguridad vial:</strong> No te detengas si personas en bicicleta o motocicleta te hacen señas en las avenidas previas diciendo que "el embarcadero está cerrado". Conduce directo hasta el estacionamiento interno cerrado del embarcadero.
                    </div>
                </div>

                <!-- Pestaña 4: Transporte Público (RTP / Corredores) -->
                <div id="panel-bus" class="transport-panel hidden space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
                        <div>
                            <span class="px-3 py-1 rounded-full text-xs font-bold bg-xochiTeal-100 text-xochiTeal-800">Alternativa Económica • Ruta Directa</span>
                            <h3 class="font-display font-bold text-xl text-slate-900 mt-2">Autobuses RTP y Corredores desde Tasqueña o Periférico</h3>
                        </div>
                        <div class="text-left sm:text-right">
                            <span class="block text-xs text-slate-500">Pasaje por persona</span>
                            <span class="font-display font-extrabold text-2xl text-xochiTeal-600">$7 – $10 MXN</span>
                            <span class="block text-[11px] text-slate-400">Pago con Tarjeta MI o efectivo</span>
                        </div>
                    </div>

                    <div class="space-y-3 text-sm sm:text-base text-slate-600">
                        <p>
                            <strong class="text-slate-900">Desde Paradero Tasqueña (Andén C / D):</strong> Aborda los autobuses morados o unidades RTP con letrero <em>"Xochimilco / Nativitas / Tulyehualco"</em>. Te dejan exactamente frente al acceso principal del <strong>Embarcadero Nuevo Nativitas</strong> sin necesidad de caminar ni tomar taxi adicional.
                        </p>
                        <p>
                            <strong class="text-slate-900">Desde Metrobus Periférico Oriente o Constitución de 1917:</strong> Toma el corredor de transporte sobre Anillo Periférico en dirección <em>Cuemanco / Canal de Chalco</em> y desciende frente a la Pista Olímpica Virgilio Uribe para entrar al <strong>Embarcadero Cuemanco</strong>.
                        </p>
                    </div>
                </div>

            </div>

            <!-- BANNER INTERACTIVO DINÁMICO: CONEXIÓN ENTRE RUTA SELECCIONADA Y EFECTIVO RECOMENDADO -->
            <div id="route-cash-banner" class="mt-6 bg-gradient-to-r from-amber-50 via-orange-50 to-pink-50 border-2 border-amber-300/90 rounded-2xl p-5 sm:p-6 shadow-sm transition-all">
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-4 border-b border-amber-200/80">
                    <div class="flex items-start gap-3.5">
                        <div class="w-11 h-11 rounded-2xl bg-amber-500 text-slate-950 flex items-center justify-center text-xl font-bold shrink-0 shadow-sm">
                            💵
                        </div>
                        <div>
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-mexicanPink-600 text-white text-[11px] font-extrabold uppercase tracking-wider">Ruta activa</span>
                                <span id="selected-route-badge" class="text-xs sm:text-sm font-extrabold text-xochiTeal-800 bg-xochiTeal-100 px-3 py-0.5 rounded-full">1. Metro Línea 2 + Tren Ligero ($16 MXN ida y vuelta)</span>
                            </div>
                            <p class="font-display font-bold text-slate-900 text-base sm:text-lg mt-2">
                                Una vez seleccionada tu ruta, observa aquí los precios estimados para que te prepares con efectivo
                            </p>
                            <p id="selected-route-cash-note" class="text-xs sm:text-sm text-slate-700 mt-1 leading-relaxed">
                                Traslado ida y vuelta: <strong>$16 MXN/persona</strong> (más $15 MXN si adquieres Tarjeta MI). En los canales y embarcaderos la mayoría de comercios no aceptan tarjeta: lleva billetes de $20, $50 y $100 MXN más monedas.
                            </p>
                        </div>
                    </div>
                    <a href="#presupuesto-precios" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-mexicanPink-600 hover:bg-mexicanPink-700 text-white text-xs sm:text-sm font-bold shadow-md transition shrink-0">
                        <span>Ver tabla completa de precios</span>
                        <span>↓</span>
                    </a>
                </div>

                <!-- Desglose Visual Rápido del Efectivo Recomendado para el Día -->
                <div class="pt-4">
                    <span class="block text-[11px] font-extrabold uppercase tracking-wider text-amber-900 mb-2.5">
                        Desglose rápido de efectivo recomendado por actividad (2026):
                    </span>
                    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5 text-xs">
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🚤 Trajinera</span>
                            <strong class="text-slate-900 font-display font-extrabold">$750 / hr</strong>
                            <span class="text-[10px] text-slate-400 block">Por lancha (18 p.)</span>
                        </div>
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🌮 Mercado</span>
                            <strong class="text-mexicanPink-600 font-display font-extrabold">$90 – $180</strong>
                            <span class="text-[10px] text-slate-400 block">Comida / pers.</span>
                        </div>
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🏺 Pulque</span>
                            <strong class="text-xochiTeal-700 font-display font-extrabold">$50 – $90</strong>
                            <span class="text-[10px] text-slate-400 block">Natural o curado</span>
                        </div>
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🐸 Iguanas Ranas</span>
                            <strong class="text-mexicanPink-600 font-display font-extrabold">$50 – $100</strong>
                            <span class="text-[10px] text-slate-400 block">Cover bar flotante</span>
                        </div>
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🎺 Mariachis</span>
                            <strong class="text-slate-900 font-display font-extrabold">$180 – $280</strong>
                            <span class="text-[10px] text-slate-400 block">Por canción</span>
                        </div>
                        <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/80">
                            <span class="text-slate-500 block font-medium">🌽 Elotes / Antojos</span>
                            <strong class="text-xochiTeal-700 font-display font-extrabold">$40 – $75</strong>
                            <span class="text-[10px] text-slate-400 block">Desde canoas</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECCIÓN: TABLA COMPARATIVA DE EMBARCADEROS -->
        <section id="embarcaderos" class="scroll-mt-24">
            <div class="mb-6">
                <span class="inline-block px-3 py-1 rounded-full bg-xochiTeal-100 text-xochiTeal-800 text-xs font-bold uppercase tracking-wider mb-2">Puntos de Embarque</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    Comparativa de los Principales Embarcaderos
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Xochimilco cuenta con varios muelles oficiales. Aquí te mostramos cuál elegir según tu plan de viaje:
                </p>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-900 text-white text-xs uppercase tracking-wider">
                                <th class="py-4 px-5 font-bold">Embarcadero</th>
                                <th class="py-4 px-5 font-bold">Ambiente</th>
                                <th class="py-4 px-5 font-bold">Facilidad de Acceso</th>
                                <th class="py-4 px-5 font-bold">Mejor Horario</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-sm">
                            <tr class="hover:bg-mexicanPink-50/40 transition">
                                <td class="py-4 px-5 font-bold text-slate-900">
                                    Nuevo Nativitas
                                    <span class="block text-xs font-semibold text-mexicanPink-600 mt-0.5">★ El más icónico</span>
                                </td>
                                <td class="py-4 px-5 text-slate-600">Muy festivo, mariachis, marimba, familias y grupos de amigos.</td>
                                <td class="py-4 px-5 text-slate-600">Excelente en Uber/Auto; estacionamiento grande y mercado de artesanías.</td>
                                <td class="py-4 px-5 font-semibold text-slate-800">11:00 AM – 4:00 PM</td>
                            </tr>
                            <tr class="hover:bg-xochiTeal-50/40 transition">
                                <td class="py-4 px-5 font-bold text-slate-900">
                                    Cuemanco
                                    <span class="block text-xs font-semibold text-xochiTeal-600 mt-0.5">🌿 Reserva Ecológica</span>
                                </td>
                                <td class="py-4 px-5 text-slate-600">Tranquilo, natural, ideal para chinampas, ajolotario y fotografía.</td>
                                <td class="py-4 px-5 text-slate-600">Acceso directo sobre Periférico Sur; muy fácil en auto o app.</td>
                                <td class="py-4 px-5 font-semibold text-slate-800">6:00 AM – 11:00 AM</td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-4 px-5 font-bold text-slate-900">
                                    Fernando Celada
                                    <span class="block text-xs font-semibold text-amber-600 mt-0.5">🚇 Cerca Tren Ligero</span>
                                </td>
                                <td class="py-4 px-5 text-slate-600">Local, relajado y tradicional, con menos aglomeración.</td>
                                <td class="py-4 px-5 text-slate-600">El más cercano a pie (12 min) desde la estación terminal del Tren Ligero.</td>
                                <td class="py-4 px-5 font-semibold text-slate-800">10:00 AM – 3:00 PM</td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-4 px-5 font-bold text-slate-900">
                                    Zacapa
                                    <span class="block text-xs font-semibold text-slate-500 mt-0.5">🗿 Ruta Larga</span>
                                </td>
                                <td class="py-4 px-5 text-slate-600">Tradicional y familiar; punto de partida hacia canales profundos.</td>
                                <td class="py-4 px-5 text-slate-600">Acceso medio en taxi local o auto particular; estacionamiento propio.</td>
                                <td class="py-4 px-5 font-semibold text-slate-800">10:00 AM – 2:00 PM</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- SECCIÓN: CALENDARIO CULTURAL 2026 (12 MESES CON FOTOGRAFÍAS ALUSIVAS) -->
        <section id="eventos-anuales" class="scroll-mt-24 space-y-6">
            <div>
                <span class="inline-block px-3 py-1 rounded-full bg-mexicanPink-100 text-mexicanPink-700 text-xs font-bold uppercase tracking-wider mb-2">Calendario Cultural 2026</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    Eventos Culturales y Festividades en Xochimilco (Enero a Diciembre)
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Planifica tu visita según la época del año: cada mes Xochimilco llena sus canales, barrios y chinampas de flores, gastronomía tradicional, música y espectáculos nocturnos.
                </p>
            </div>

            <!-- Pestañas de Filtro Rápido por Temporada -->
            <div class="flex flex-wrap gap-2 bg-slate-200/80 p-1.5 rounded-2xl" role="tablist">
                <button onclick="filterEvents('all')" id="ev-filter-all" class="event-filter-btn active px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-white text-mexicanPink-600 shadow-sm transition-all">
                    🗓️ Todos los meses (12)
                </button>
                <button onclick="filterEvents('q1')" id="ev-filter-q1" class="event-filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    🌸 Ene – Abr (Primavera)
                </button>
                <button onclick="filterEvents('q2')" id="ev-filter-q2" class="event-filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    ☀️ May – Ago (Verano)
                </button>
                <button onclick="filterEvents('q3')" id="ev-filter-q3" class="event-filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all">
                    🕯️ Sep – Dic (Otoño / Invierno)
                </button>
            </div>

            <!-- Cuadrícula de 12 Tarjetas Mensuales con Fotografías Alusivas -->
            <div id="events-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

                <!-- 1. ENERO -->
                <article data-season="q1" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-mexicanPink-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-amber-100">
                            <img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/d97706/ffffff?text=Enero+Feria+de+la+Alegria+y+el+Olivo'"
                                 alt="Pan tradicional y amaranto en Enero en Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-amber-500 text-slate-950 text-xs font-extrabold uppercase tracking-wider shadow">Enero</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Gastronomía</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Feria de la Alegría y el Olivo / Rosca en los Canales
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Celebración del amaranto artesanal en Santiago Tulyehualco y paseos matutinos compartiendo Rosca de Reyes y chocolate caliente a bordo de trajineras.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Enero%20(Feria%20de%20la%20Alegr%C3%ADa%20y%20el%20Olivo)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 2. FEBRERO -->
                <article data-season="q1" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-mexicanPink-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-pink-100">
                            <img src="https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/E4007C/ffffff?text=Febrero+Candelaria+y+San+Valentin'"
                                 alt="Flores rojas y rosas para San Valentín en Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-mexicanPink-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Febrero</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Tradición & Romance</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Día de la Candelaria y San Valentín en Trajinera
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                El 2 de febrero miles de familias celebran al Niñopa con tamales y atole. El 14 de febrero destaca por trajineras decoradas con flores frescas y serenata.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Febrero%20(Candelaria%20y%20San%20Valent%C3%ADn)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 3. MARZO -->
                <article data-season="q1" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-xochiTeal-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-teal-100">
                            <img src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/0D9488/ffffff?text=Marzo+Equinoccio+de+Primavera'"
                                 alt="Amanecer dorado de primavera sobre campos y canales"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-xochiTeal-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Marzo</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Naturaleza</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Equinoccio de Primavera en los Canales y Chinampas
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Recibe la primavera navegando al alba entre la neblina de Cuemanco con ceremonias prehispánicas, música acústica y desayuno tradicional chinampero.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Marzo%20(Equinoccio%20de%20Primavera)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 4. ABRIL -->
                <article data-season="q1" class="event-card bg-white rounded-2xl border-2 border-mexicanPink-300 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-pink-100">
                            <img src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/E4007C/ffffff?text=Abril+La+Flor+Mas+Bella+del+Ejido'"
                                 alt="Jardín lleno de flores coloridas para La Flor Más Bella del Ejido"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-mexicanPink-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Abril</span>
                            <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-amber-400 text-slate-950 text-[10px] font-extrabold uppercase shadow">★ Fiesta Mayor</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                La Flor Más Bella del Ejido
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                La festividad más emblemática de Xochimilco con más de 200 años de historia: desfile de canoas y trajineras alegóricas, trajes típicos, flores y conciertos.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Abril%20(La%20Flor%20M%C3%A1s%20Bella%20del%20Ejido)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 5. MAYO -->
                <article data-season="q2" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-amber-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-amber-100">
                            <img src="https://images.unsplash.com/photo-1501443762994-82bd5dace89a?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/f59e0b/ffffff?text=Mayo+Feria+de+la+Nieve'"
                                 alt="Nieves artesanales de sabores tradicionales en Mayo"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-amber-500 text-slate-950 text-xs font-extrabold uppercase tracking-wider shadow">Mayo</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Familia & Sabores</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Feria de la Nieve en Tulyehualco y Día de las Madres
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Prueba más de 100 sabores exóticos de nieves artesanales (pétalos de rosa, mole, pulque) y festeja a mamá en trajinera con mariachi y arreglos florales.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Mayo%20(Feria%20de%20la%20Nieve)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 6. JUNIO -->
                <article data-season="q2" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-xochiTeal-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-teal-100">
                            <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/0D9488/ffffff?text=Junio+Luciernagas+y+Ajolotes'"
                                 alt="Vegetación verde y canales ecológicos de Xochimilco en Junio"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-xochiTeal-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Junio</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Ecoturismo</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Temporada de Luciérnagas y Ajolotes
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Con las primeras lluvias los canales reverdecen al máximo. Recorridos ecológicos al atardecer por chinampas protegidas y visita guiada a santuarios del ajolote.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Junio%20(Temporada%20de%20Luci%C3%A9rnagas%20y%20Ajolotes)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 7. JULIO -->
                <article data-season="q2" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-xochiTeal-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-emerald-100">
                            <img src="https://images.unsplash.com/photo-1585464231875-d9ef1f5ad396?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/0f766e/ffffff?text=Julio+Festivales+de+Verano'"
                                 alt="Trajineras navegando en los Festivales de Verano en Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-xochiTeal-700 text-white text-xs font-extrabold uppercase tracking-wider shadow">Julio</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Vacaciones</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Festivales de Verano y Recorridos Chinamperos
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Temporada vacacional con muestras de danza folclórica, exposición de viveros ornamentales, gastronomía local y paseos familiares en trajinera.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Julio%20(Festivales%20de%20Verano)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 8. AGOSTO -->
                <article data-season="q2" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-amber-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-amber-100">
                            <img src="https://images.unsplash.com/photo-1551754655-cd27e38d2076?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/d97706/ffffff?text=Agosto+Feria+del+Elote'"
                                 alt="Mazorcas de maíz fresco para la Feria del Elote en Agosto"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-amber-500 text-slate-950 text-xs font-extrabold uppercase tracking-wider shadow">Agosto</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Cosecha & Maíz</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Feria del Elote y el Maíz Nativo
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Cosecha de verano en las chinampas y pueblos originarios: degusta esquites, chileatole, tlacoyos de maíz azul y pan de elote recién horneado.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Agosto%20(Feria%20del%20Elote)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 9. SEPTIEMBRE -->
                <article data-season="q3" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-emerald-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-emerald-100">
                            <img src="https://images.unsplash.com/photo-1518105779142-d975f22f1b0a?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/059669/ffffff?text=Septiembre+Fiestas+Patrias'"
                                 alt="Celebración mexicana colorida en Septiembre en Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Septiembre</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Mes Patrio</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Fiesta Patronal de San Bernardino y Fiestas Patrias
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Danzas de chinelos, portadas florales monumentales en el centro histórico y noches mexicanas sobre trajineras iluminadas tricolor con mariachi y antojitos.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Septiembre%20(Fiestas%20Patrias)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 10. OCTUBRE -->
                <article data-season="q3" class="event-card bg-white rounded-2xl border-2 border-amber-300 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-slate-900">
                            <img src="https://images.unsplash.com/photo-1509248961158-e54f6934749c?auto=format&fit=crop&w=900&q=80"
                                 onerror="this.src='https://placehold.co/800x450/1e1b4b/ffffff?text=La+Llorona+en+Xochimilco+Cuemanco'"
                                 alt="Representación nocturna de La Llorona en los canales de Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-orange-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Octubre</span>
                            <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-amber-400 text-slate-950 text-[10px] font-extrabold uppercase shadow">★ Teatro Nocturno</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                La Llorona en Xochimilco (Embarcadero Cuemanco)
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Temporada 2026 de teatro nocturno místico sobre el agua en la Laguna de Tlilac, iluminada con antorchas y niebla. Entrada desde <strong>$560 – $750 MXN</strong> con recorrido en trajinera incluido.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Octubre%20(La%20Llorona%20en%20Cuemanco)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 11. NOVIEMBRE -->
                <article data-season="q3" class="event-card bg-white rounded-2xl border-2 border-mexicanPink-300 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-orange-100">
                            <img src="https://www.alamo.com.mx/blog/wp-content/uploads/2025/09/dia-de-muertos-2.jpg"
                                 onerror="this.src='https://placehold.co/800x450/E4007C/ffffff?text=Dia+de+Muertos+en+Xochimilco'"
                                 alt="Trajinera adornada con flores de cempasúchil y catrinas en Día de Muertos en Xochimilco"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-mexicanPink-600 text-white text-xs font-extrabold uppercase tracking-wider shadow">Noviembre</span>
                            <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-amber-400 text-slate-950 text-[10px] font-extrabold uppercase shadow">★ Tradición Viva</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Día de Muertos y Alumbrada
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Ofrendas flotantes en los canales, paseos nocturnos con leyendas tradicionales, pan de muerto artesanal y la mística Alumbrada en San Andrés Mixquic.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Noviembre%20(D%C3%ADa%20de%20Muertos%20y%20Alumbrada)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

                <!-- 12. DICIEMBRE -->
                <article data-season="q3" class="event-card bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-mexicanPink-300 transition flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 overflow-hidden bg-red-100">
                            <img src="https://images.unsplash.com/photo-1512389142860-9c449e58a543?auto=format&fit=crop&w=800&q=80"
                                 onerror="this.src='https://placehold.co/800x450/be123c/ffffff?text=Diciembre+Posadas+y+Ruta+de+la+Nochebuena'"
                                 alt="Ambiente navideño y flores rojas de Nochebuena en Diciembre"
                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-rose-700 text-white text-xs font-extrabold uppercase tracking-wider shadow">Diciembre</span>
                            <span class="absolute bottom-3 right-3 px-2.5 py-0.5 rounded-full bg-slate-900/75 text-white text-[11px] font-semibold backdrop-blur-sm">Navidad</span>
                        </div>
                        <div class="p-5">
                            <h3 class="font-display font-bold text-lg text-slate-900 leading-snug">
                                Posadas y Ruta de la Nochebuena
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                Recorre los viveros de flores de Nochebuena en San Luis Tlaxialtemalco y celebra posadas navideñas a bordo de trajineras con ponche caliente, luces y piñatas.
                            </p>
                        </div>
                    </div>
                    <div class="px-5 pb-5 pt-3 border-t border-slate-100">
                        <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20consultar%20fechas%20para%20Diciembre%20(Posadas%20y%20Ruta%20de%20la%20Nochebuena)." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-whatsapp-700 hover:text-whatsapp-600 transition">
                            <span>📱 Consultar fechas por WhatsApp</span>
                            <span>→</span>
                        </a>
                    </div>
                </article>

            </div>
        </section>

        <!-- SECCIÓN: TARIFAS OFICIALES Y CONSEJOS PRÁCTICOS -->
        <section id="tarifas-consejos" class="scroll-mt-24 space-y-6">
            <div>
                <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider mb-2">Guía del Viajero</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    Tarifas Oficiales por Trajinera y Consejos Clave
                </h2>
            </div>

            <!-- Tarjeta destacada sobre tarifa por embarcación -->
            <div class="bg-gradient-to-r from-mexicanPink-600 to-xochiTeal-600 rounded-2xl p-6 text-white shadow-md">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-wider bg-white/20 px-2.5 py-1 rounded-full">Regla de Oro en Xochimilco</span>
                        <h3 class="font-display font-extrabold text-xl sm:text-2xl mt-2">
                            La renta oficial es POR TRAJINERA, no por persona
                        </h3>
                        <p class="text-sm text-white/90 mt-1.5 leading-relaxed">
                            La tarifa regulada por la Alcaldía es de <strong>$750 MXN por hora por embarcación</strong> (capacidad máxima 18 personas). Si van 10 amigos, ¡pagan solo $75 MXN por persona la hora!
                        </p>
                    </div>
                    <div class="bg-white/15 backdrop-blur-sm rounded-2xl p-4 text-center shrink-0 border border-white/20">
                        <span class="block text-xs uppercase font-bold text-amber-200">Tarifa Oficial</span>
                        <span class="font-display font-extrabold text-3xl block">$750</span>
                        <span class="text-xs">MXN / hora / lancha</span>
                    </div>
                </div>
            </div>

            <!-- Grid de 4 Consejos Prácticos -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <h4 class="font-display font-bold text-slate-900 flex items-center gap-2">
                        <span class="w-7 h-7 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center text-sm">🎒</span>
                        ¿Qué llevar en tu mochila?
                    </h4>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                        Bloqueador solar biodegradable, gorra o sombrero, lentes de sol, repelente de mosquitos y un suéter ligero si tomas un recorrido al amanecer o atardecer.
                    </p>
                </div>

                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <h4 class="font-display font-bold text-slate-900 flex items-center gap-2">
                        <span class="w-7 h-7 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center text-sm">💵</span>
                        Lleva efectivo en billetes chicos
                    </h4>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                        En medio de los canales no hay señal para pagos con tarjeta. Lleva billetes de $50, $100 y $200 MXN para antojitos, baños ($5-$10 MXN) o canciones de mariachi.
                    </p>
                </div>

                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <h4 class="font-display font-bold text-slate-900 flex items-center gap-2">
                        <span class="w-7 h-7 rounded-lg bg-mexicanPink-100 text-mexicanPink-700 flex items-center justify-center text-sm">🛡️</span>
                        Seguridad y Módulos Oficiales
                    </h4>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                        Acude siempre a las taquillas oficiales dentro del embarcadero o comunícate con <strong>Entre Canales y Flores</strong>. Pregunta siempre los precios antes de pedir comida o música.
                    </p>
                </div>

                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <h4 class="font-display font-bold text-slate-900 flex items-center gap-2">
                        <span class="w-7 h-7 rounded-lg bg-xochiTeal-100 text-xochiTeal-700 flex items-center justify-center text-sm">⏰</span>
                        Horarios Ideales de Visita
                    </h4>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                        Para fiesta y música: sábados y domingos de 12:00 PM a 4:00 PM. Para tranquilidad, fotografía y naturaleza: martes a viernes por la mañana o recorridos de amanecer a las 6:00 AM.
                    </p>
                </div>
            </div>
        </section>

        <!-- SECCIÓN: PRESUPUESTO Y PRECIOS PROMEDIO DE ACTIVIDADES Y ANTOJITOS -->
        <section id="presupuesto-precios" class="scroll-mt-24 space-y-6">
            <div>
                <span class="inline-block px-3 py-1 rounded-full bg-orange-100 text-orange-800 text-xs font-bold uppercase tracking-wider mb-2">Calcula tu Presupuesto</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    Presupuesto y Precios Promedio en Xochimilco (2026)
                </h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">
                    Además de la renta oficial de la trajinera ($750 MXN/hr), revisa los costos promedio de comida en el mercado, bebidas tradicionales, música en vivo y paradas populares dentro de los canales:
                </p>
            </div>

            <!-- Aviso Sincronizado con la Ruta Elegida -->
            <div class="bg-gradient-to-r from-xochiTeal-50 via-white to-mexicanPink-50 border border-xochiTeal-200 rounded-2xl p-5 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1">
                    <div class="flex flex-wrap items-center gap-2">
                        <span class="text-xs font-extrabold uppercase tracking-wider text-mexicanPink-600">📌 Preparación de Efectivo</span>
                        <span id="budget-sync-route" class="px-2.5 py-0.5 rounded-full bg-xochiTeal-600 text-white text-xs font-bold">Ruta elegida: Metro + Tren Ligero ($16 MXN ida y vuelta)</span>
                    </div>
                    <p class="text-sm font-bold text-slate-900 pt-1">
                        Una vez seleccionada tu ruta, observa aquí los precios estimados para que te prepares con efectivo:
                    </p>
                    <p id="budget-sync-summary" class="text-xs sm:text-sm text-slate-600">
                        Para un día completo (traslado en Metro + Tren Ligero, trajinera compartida, comida en el mercado, pulque y antojitos), te sugerimos llevar entre <strong>$450 y $850 MXN por persona en efectivo</strong>.
                    </p>
                </div>
                <a href="#como-llegar" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-white hover:bg-slate-50 text-xochiTeal-800 border border-xochiTeal-300 text-xs font-bold shrink-0 transition">
                    ↑ Cambiar ruta de llegada
                </a>
            </div>

            <!-- Tarjetas de Precios Promedio -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                
                <!-- Item 1: Comer en el Mercado -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-mexicanPink-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center text-xl shrink-0">🌮</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Comer en el Mercado de Xochimilco</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Quesadillas de comal, tlacoyos, sopes, barbacoa, pancita o comida corrida completa con agua fresca.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-mexicanPink-600 block">$90 – $180</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / persona</span>
                    </div>
                </div>

                <!-- Item 2: Pulque natural o curado -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-xochiTeal-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-xochiTeal-100 text-xochiTeal-700 flex items-center justify-center text-xl shrink-0">🏺</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Tomar un Pulque Natural o Curado</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Jarro o vaso de 1 litro (natural o curado de piñón, avena, guayaba o mazapán) en pulquería local o lancha.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-xochiTeal-600 block">$50 – $90</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / litro</span>
                    </div>
                </div>

                <!-- Item 3: Bar Flotante Iguanas Ranas -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-mexicanPink-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-xl shrink-0">🐸</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Entrada al Bar Flotante "Iguanas Ranas"</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Cover de acceso al famoso bar en medio de los canales con música y pista (consumo de bebidas aparte: $80 – $150 MXN).
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-mexicanPink-600 block">$50 – $100</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / cover</span>
                    </div>
                </div>

                <!-- Item 4: Canción con Mariachis -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-amber-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-pink-100 text-mexicanPink-700 flex items-center justify-center text-xl shrink-0">🎺</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Canción con Mariachis, Marimba o Trío</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Música en vivo desde lancha acompañante. Paquetes de 3 canciones suelen rondar los $500 – $650 MXN.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-mexicanPink-600 block">$180 – $280</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / canción</span>
                    </div>
                </div>

                <!-- Item 5: Elotes, esquites y botanas -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-amber-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-yellow-100 text-yellow-700 flex items-center justify-center text-xl shrink-0">🌽</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Elotes, Esquites y Chicharrones Preparados</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Botanas tradicionales vendidas directamente desde canoas que se acercan a tu trajinera durante el paseo.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-xochiTeal-600 block">$40 – $75</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / pieza</span>
                    </div>
                </div>

                <!-- Item 6: Micheladas y bebidas en lancha-bar -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-xochiTeal-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-sky-100 text-sky-700 flex items-center justify-center text-xl shrink-0">🍹</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Micheladas y Azulitos en Lancha-Bar</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Vaso de 1 litro preparado al momento con escarchado, gomitas, cerveza o bebidas preparadas en los canales.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-xochiTeal-600 block">$90 – $140</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / litro</span>
                    </div>
                </div>

                <!-- Item 7: Fotografía impresa instantánea -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-mexicanPink-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-purple-100 text-purple-700 flex items-center justify-center text-xl shrink-0">📸</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Fotografía Impresa de Recuerdo</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Fotógrafos en lancha que retratan a todo tu grupo frente al arco floral de la trajinera y entregan impresa al instante.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-mexicanPink-600 block">$100 – $150</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / foto</span>
                    </div>
                </div>

                <!-- Item 8: Entrada a Chinampa / Ajolotario / Isla de las Muñecas -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:border-xochiTeal-300 transition flex items-start justify-between gap-4">
                    <div class="flex gap-3.5">
                        <span class="w-11 h-11 rounded-2xl bg-teal-100 text-teal-700 flex items-center justify-center text-xl shrink-0">🦎</span>
                        <div>
                            <h3 class="font-display font-bold text-slate-900 text-base">Entrada a Ajolotario / Chinampa / Isla de las Muñecas</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
                                Acceso opcional a santuarios de conservación del ajolote mexicano, chinampas agrícolas o islas temáticas.
                            </p>
                        </div>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="font-display font-extrabold text-base sm:text-lg text-xochiTeal-600 block">$50 – $120</span>
                        <span class="text-[11px] font-semibold text-slate-400">MXN / persona</span>
                    </div>
                </div>

            </div>

            <!-- Nota Práctica de Presupuesto en Efectivo -->
            <div class="bg-amber-50 border border-amber-200 rounded-2xl p-5 flex items-start gap-3.5 text-xs sm:text-sm text-amber-950">
                <span class="text-xl shrink-0">💡</span>
                <p class="leading-relaxed">
                    <strong>Consejo práctico para tu bolsillo:</strong> Todos los precios anteriores son promedios de referencia y se pagan <strong>en efectivo</strong> dentro de los canales (no hay cajeros automáticos ni señal estable para terminales bancarias). Lleva billetes de baja denominación ($20, $50 y $100 MXN) y recuerda <strong>acordar siempre el precio por canción</strong> con los mariachis o marimbas antes de que comiencen a tocar.
                </p>
            </div>
        </section>

        <!-- SECCIÓN: PREGUNTAS FRECUENTES (FAQ CON ACORDEONES) -->
        <section id="faq" class="scroll-mt-24">
            <div class="mb-5">
                <span class="inline-block px-3 py-1 rounded-full bg-slate-200 text-slate-700 text-xs font-bold uppercase tracking-wider mb-2">Resolvemos tus dudas</span>
                <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900">
                    Preguntas Frecuentes sobre Xochimilco
                </h2>
            </div>

            <div class="space-y-3">
                <!-- FAQ 1 -->
                <div class="bg-white border border-slate-200 rounded-2xl overflow-hidden">
                    <button onclick="toggleFaq(0)" class="w-full flex items-center justify-between p-5 text-left font-bold text-slate-900 hover:bg-slate-50 transition text-sm sm:text-base">
                        <span>¿Puedo subir con mi propia comida, hielera y bebidas a la trajinera?</span>
                        <svg id="faq-icon-0" class="w-5 h-5 text-mexicanPink-600 shrink-0 transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                    <div id="faq-content-0" class="hidden px-5 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                        ¡Sí, sin problema! Puedes llevar tus propios alimentos, botanas y bebidas sin ningún costo extra. Además, durante el recorrido pasan lanchas-cocina ofreciendo quesadillas, elotes, esquites, micheladas y pulque recién preparado.
                    </div>
                </div>

                <!-- FAQ 2 -->
                <div class="bg-white border border-slate-200 rounded-2xl overflow-hidden">
                    <button onclick="toggleFaq(1)" class="w-full flex items-center justify-between p-5 text-left font-bold text-slate-900 hover:bg-slate-50 transition text-sm sm:text-base">
                        <span>¿Cuántas horas dura el recorrido recomendado?</span>
                        <svg id="faq-icon-1" class="w-5 h-5 text-mexicanPink-600 shrink-0 transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                    <div id="faq-content-1" class="hidden px-5 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                        El paseo clásico dura <strong>2 a 3 horas</strong>, tiempo suficiente para recorrer los canales principales, comer a bordo y escuchar música. Si deseas visitar el Ajolotario, chinampas activas o la Isla de las Muñecas, te recomendamos elegir un recorrido de <strong>3.5 a 5 horas</strong>.
                    </div>
                </div>

                <!-- FAQ 3 -->
                <div class="bg-white border border-slate-200 rounded-2xl overflow-hidden">
                    <button onclick="toggleFaq(2)" class="w-full flex items-center justify-between p-5 text-left font-bold text-slate-900 hover:bg-slate-50 transition text-sm sm:text-base">
                        <span>¿Qué pasa si llueve el día de mi visita?</span>
                        <svg id="faq-icon-2" class="w-5 h-5 text-mexicanPink-600 shrink-0 transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                    <div id="faq-content-2" class="hidden px-5 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                        Todas las trajineras cuentan con techo impermeable y cortinas laterales enrollables para protegerte de la lluvia sin interrumpir el paseo.
                    </div>
                </div>
            </div>
        </section>

        <!-- SECCIÓN: CONTACTO DIRECTO -->
        <section id="contacto" class="scroll-mt-24">
            <div class="bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
                <div class="space-y-2 max-w-xl">
                    <span class="inline-block px-3 py-1 rounded-full bg-mexicanPink-100 text-mexicanPink-700 text-xs font-bold uppercase tracking-wider">Contacto Oficial</span>
                    <h2 class="font-display font-extrabold text-2xl text-slate-900">
                        ¿Tienes preguntas sobre tu visita a Xochimilco?
                    </h2>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        En <strong>Entre Canales y Flores</strong> te orientamos directamente sobre horarios, embarcaderos, niveles de afluencia y festividades culturales de la temporada.
                    </p>
                </div>
                <div class="flex flex-wrap items-center gap-3 w-full md:w-auto shrink-0">
                    <button type="button" onclick="openAssistant()" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-xochiTeal-600 hover:bg-xochiTeal-700 text-white text-xs sm:text-sm font-bold transition shadow-sm">
                        <span>🤖 Asistente de Rutas</span>
                    </button>
                    <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20hablar%20con%20un%20agente%20tur%C3%ADstico%20sobre%20Xochimilco." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-whatsapp-600 hover:bg-whatsapp-500 text-white text-xs sm:text-sm font-bold transition shadow-sm">
                        <span>📱 WhatsApp: +52 55 7417 3027</span>
                    </a>
                </div>
            </div>
        </section>

    </main>

    <!-- 4. FOOTER MINIMALISTA -->
    <footer class="bg-slate-950 text-slate-300 border-t border-slate-800 mt-12 pb-24 sm:pb-12">
        <div class="max-w-[1150px] mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-2.5">
                <span class="w-8 h-8 rounded-xl bg-gradient-to-tr from-mexicanPink-600 to-xochiTeal-600 flex items-center justify-center text-white font-display font-extrabold text-xs">
                    EC
                </span>
                <span class="font-display font-extrabold text-base text-white">
                    Entre <span class="text-pink-400">Canales</span> y <span class="text-teal-400">Flores</span>
                </span>
            </div>

            <!-- Únicamente Redes Sociales, Correo y WhatsApp -->
            <div class="flex flex-wrap items-center justify-center gap-3 sm:gap-4">
                <a href="https://www.facebook.com/profile.php?id=61596992856637" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-[#1877F2] hover:bg-[#166FE5] text-white text-xs sm:text-sm font-bold transition shadow-sm">
                    <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/>
                    </svg>
                    <span>Facebook</span>
                </a>
                <a href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20me%20gustar%C3%ADa%20informaci%C3%B3n%20sobre%20Xochimilco." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-whatsapp-600 hover:bg-whatsapp-500 text-white text-xs sm:text-sm font-bold transition shadow-sm">
                    <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
                    </svg>
                    <span>+52 55 7417 3027</span>
                </a>
                <a href="mailto:entrecanalesyfloresldr@gmail.com?subject=Informaci%C3%B3n%20Xochimilco%20-%20Entre%20Canales%20y%20Flores" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-700 text-xs sm:text-sm font-semibold transition">
                    <span>✉️ entrecanalesyfloresldr@gmail.com</span>
                </a>
            </div>
        </div>
    </footer>

    <!-- 5. ASISTENTE VIRTUAL FLOTANTE DE RUTAS Y SATURACIÓN -->
    <div id="ecf-assistant-wrapper" class="fixed bottom-4 right-4 sm:bottom-6 sm:right-6 z-50 flex flex-col items-end">
        <!-- Ventana de Chat -->
        <div id="ecf-assistant-window" class="hidden mb-3 w-[350px] sm:w-[390px] max-w-[calc(100vw-2rem)] bg-white rounded-3xl shadow-2xl border border-slate-200 overflow-hidden flex flex-col transition-all">
            <!-- Cabecera del Asistente -->
            <div class="bg-gradient-to-r from-[#075E54] via-[#128C7E] to-xochiTeal-700 text-white px-4 py-3.5 flex items-center justify-between gap-2">
                <div class="flex items-center gap-3 min-w-0">
                    <div class="w-10 h-10 rounded-2xl bg-amber-400 text-slate-950 font-display font-extrabold text-sm flex items-center justify-center shrink-0 shadow">
                        EC
                    </div>
                    <div class="min-w-0">
                        <h3 class="font-display font-bold text-sm leading-tight truncate">Asistente Entre Canales y Flores</h3>
                        <p class="text-[11px] text-emerald-100 flex items-center gap-1.5 mt-0.5">
                            <span class="w-2 h-2 rounded-full bg-emerald-300 animate-pulse"></span>
                            <span>Semáforo de Saturación y Rutas</span>
                        </p>
                    </div>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                    <button type="button" onclick="resetAssistantChat()" title="Reiniciar diagnóstico" class="px-2 py-1 rounded-lg bg-white/15 hover:bg-white/25 text-[11px] font-bold transition">
                        Reiniciar
                    </button>
                    <button type="button" onclick="toggleAssistant()" aria-label="Cerrar asistente" class="p-1.5 rounded-lg hover:bg-white/15 text-white transition">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                    </button>
                </div>
            </div>

            <!-- Cuerpo de Mensajes -->
            <div id="ecf-chat-messages" class="bg-[#ECE5DD] p-3.5 h-[300px] sm:h-[325px] overflow-y-auto space-y-2.5 text-xs sm:text-[13px]">
                <!-- Los mensajes se renderizan dinámicamente con JS -->
            </div>

            <!-- Zona de Opciones Rápidas (Paso 1, Paso 2 o Acciones Post-Diagnóstico) -->
            <div id="ecf-chat-options" class="bg-slate-50 px-3 py-2.5 border-t border-slate-200 flex flex-wrap gap-1.5">
                <!-- Botones dinámicos según el paso del flujo -->
            </div>

            <!-- Campo de Texto Libre -->
            <form onsubmit="handleAssistantForm(event)" class="bg-white px-3 py-2 border-t border-slate-200 flex items-center gap-2">
                <input id="ecf-chat-input" type="text" placeholder="Escribe tu duda (ej. saturación, precios)..." class="flex-1 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full px-3.5 py-2 focus:outline-none focus:border-xochiTeal-600 focus:bg-white transition">
                <button type="submit" aria-label="Enviar consulta" class="w-9 h-9 rounded-full bg-[#128C7E] hover:bg-[#075E54] text-white flex items-center justify-center shrink-0 shadow-sm transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M5 12h14M12 5l7 7-7 7"/></svg>
                </button>
            </form>

            <!-- Botón Siempre Visible para Contactar Agente Turístico por WhatsApp -->
            <a id="ecf-whatsapp-agent-btn" href="https://wa.me/525574173027?text=Hola%20Entre%20Canales%20y%20Flores%2C%20quiero%20hablar%20con%20un%20agente%20tur%C3%ADstico%20sobre%20Xochimilco." target="_blank" rel="noopener noreferrer" class="bg-whatsapp-600 hover:bg-whatsapp-500 text-white px-4 py-3 text-xs font-extrabold flex items-center justify-center gap-2 transition">
                <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
                </svg>
                <span>Hablar con un agente turístico por WhatsApp</span>
            </a>
        </div>

        <!-- Burbuja Flotante Disparadora -->
        <button type="button" onclick="toggleAssistant()" class="group inline-flex items-center gap-2.5 px-4 py-3.5 rounded-full bg-gradient-to-r from-[#128C7E] to-whatsapp-600 hover:brightness-105 text-white shadow-xl shadow-emerald-950/30 border-2 border-white transition-all hover:scale-105">
            <span class="relative flex h-3 w-3">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-300 opacity-75"></span>
                <span class="relative inline-flex rounded-full h-3 w-3 bg-amber-300"></span>
            </span>
            <span class="font-display font-extrabold text-xs sm:text-sm tracking-tight">¿Qué ruta te conviene? · Asistente</span>
        </button>
    </div>

    <!-- 6. JAVASCRIPT INTERACTIVO -->
    <script>
        // Filtro por perfil en la sección de Las 3 Rutas Optimizadas
        function filterRoutes(typeKey) {
            document.querySelectorAll('.route-filter-btn').forEach(btn => {
                btn.classList.remove('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                btn.classList.add('text-slate-600');
            });
            const activeBtn = document.getElementById(`route-filter-${typeKey}`);
            if (activeBtn) {
                activeBtn.classList.add('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                activeBtn.classList.remove('text-slate-600');
            }

            document.querySelectorAll('.route-plan-card').forEach(card => {
                if (typeKey === 'all' || card.getAttribute('data-route-type') === typeKey) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        }

        // 0. Menú móvil desplegable
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        if (mobileMenuBtn && mobileMenu) {
            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            mobileMenu.querySelectorAll('a').forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });
        }

        // 1. Pestañas de "Cómo llegar" y actualización dinámica del banner de efectivo
        const routeBudgetData = {
            metro: {
                badge: '1. Metro Línea 2 + Tren Ligero ($16 MXN ida y vuelta)',
                cashNote: 'Traslado ida y vuelta: $16 MXN/persona (más $15 MXN si adquieres Tarjeta MI). En los canales y embarcaderos la mayoría de comercios no aceptan tarjeta: lleva billetes de $20, $50 y $100 MXN más monedas.',
                syncTitle: 'Ruta elegida: Metro + Tren Ligero ($16 MXN ida y vuelta)',
                syncSummary: 'Para un día completo (traslado en Metro + Tren Ligero, trajinera compartida, comida en el mercado, pulque y antojitos), te sugerimos llevar entre $450 y $850 MXN por persona en efectivo.'
            },
            uber: {
                badge: '2. Uber / DiDi ($220 – $360 MXN por trayecto)',
                cashNote: 'Aunque pagues la app con tarjeta, dentro de los canales y embarcaderos la mayoría de comercios no aceptan tarjeta: lleva entre $500 y $900 MXN por persona en billetes chicos ($50 y $100 MXN) y monedas.',
                syncTitle: 'Ruta elegida: Uber / DiDi ($440 – $720 MXN ida y vuelta por auto)',
                syncSummary: 'Considerando el viaje compartido en app más trajinera, comida en el mercado, pulque o mariachi, prepara entre $500 y $950 MXN por persona en efectivo para tus consumos en los canales.'
            },
            auto: {
                badge: '3. Auto Propio (Estacionamiento $60 – $100 MXN efectivo)',
                cashNote: 'El estacionamiento oficial dentro del embarcadero se paga en efectivo ($60 – $100 MXN tarifa única) y en los canales no hay terminal bancaria: lleva billetes chicos y monedas suficientes.',
                syncTitle: 'Ruta elegida: Auto Propio ($60 – $100 MXN estacionamiento)',
                syncSummary: 'Suma el estacionamiento oficial en efectivo más la renta de trajinera ($750 MXN/hr por lancha), comida en el mercado y antojitos: lleva alrededor de $550 a $1,000 MXN por persona en billetes chicos.'
            },
            bus: {
                badge: '4. Transporte Público RTP / Corredor ($14 – $20 MXN ida y vuelta)',
                cashNote: 'Traslado ida y vuelta muy económico ($14 – $20 MXN con Tarjeta MI o monedas). En los canales y embarcaderos no aceptan tarjeta: prepara billetes de $20, $50 y $100 MXN para comida, pulque y trajinera.',
                syncTitle: 'Ruta elegida: Transporte Público RTP / Corredor ($14 – $20 MXN)',
                syncSummary: 'Con un gasto mínimo de traslado, destina tu efectivo a trajinera compartida, mercado, pulque y mariachis: te recomendamos llevar entre $450 y $850 MXN por persona en billetes chicos.'
            }
        };

        function switchTransportTab(tabKey) {
            document.querySelectorAll('.transport-tab').forEach(btn => {
                btn.classList.remove('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                btn.classList.add('text-slate-600');
            });
            const activeBtn = document.getElementById(`tab-${tabKey}`);
            if (activeBtn) {
                activeBtn.classList.add('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                activeBtn.classList.remove('text-slate-600');
            }

            document.querySelectorAll('.transport-panel').forEach(panel => {
                panel.classList.add('hidden');
            });
            const activePanel = document.getElementById(`panel-${tabKey}`);
            if (activePanel) {
                activePanel.classList.remove('hidden');
            }

            // Actualizar dinámicamente el banner de efectivo y la sección de presupuesto
            const data = routeBudgetData[tabKey];
            if (data) {
                const badgeEl = document.getElementById('selected-route-badge');
                const noteEl = document.getElementById('selected-route-cash-note');
                const syncTitleEl = document.getElementById('budget-sync-route');
                const syncSummaryEl = document.getElementById('budget-sync-summary');

                if (badgeEl) badgeEl.textContent = data.badge;
                if (noteEl) noteEl.textContent = data.cashNote;
                if (syncTitleEl) syncTitleEl.textContent = data.syncTitle;
                if (syncSummaryEl) syncSummaryEl.textContent = data.syncSummary;
            }
        }

        // 2. Filtro por temporada del Calendario Anual de Eventos
        function filterEvents(seasonKey) {
            document.querySelectorAll('.event-filter-btn').forEach(btn => {
                btn.classList.remove('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                btn.classList.add('text-slate-600');
            });
            const activeBtn = document.getElementById(`ev-filter-${seasonKey}`);
            if (activeBtn) {
                activeBtn.classList.add('active', 'bg-white', 'text-mexicanPink-600', 'shadow-sm');
                activeBtn.classList.remove('text-slate-600');
            }

            document.querySelectorAll('.event-card').forEach(card => {
                if (seasonKey === 'all' || card.getAttribute('data-season') === seasonKey) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        }

        // 3. Acordeón FAQ
        function toggleFaq(index) {
            const content = document.getElementById(`faq-content-${index}`);
            const icon = document.getElementById(`faq-icon-${index}`);
            if (content) content.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        // 4. ASISTENTE VIRTUAL DE RUTAS Y SATURACIÓN
        const assistantState = {
            step: 1,
            profileKey: null,
            profileLabel: 'Sin definir',
            crowdKey: null,
            crowdLabel: 'Sin definir',
            recommendedRoute: 'Por definir',
            recommendedPier: 'Nuevo Nativitas / Cuemanco',
            lastQuestion: ''
        };

        const PROFILE_META = {
            familia: { label: '👨‍👩‍👧‍👦 Familia (con niños)' },
            amigos: { label: '🍻 Grupo de amigos' },
            pareja: { label: '💑 Pareja' },
            extranjero: { label: '🌎 Turista extranjero' }
        };

        const CROWD_META = {
            baja: { label: '🟢 Entre semana (Lun–Jue)', status: 'Óptimo (<45% saturación)' },
            media: { label: '🟡 Fin de semana regular', status: 'Moderado (45–69% saturación)' },
            alta: { label: '🔴 Temporada alta / Puente', status: 'Saturado (≥70% en zonas céntricas)' }
        };

        function openAssistant() {
            const win = document.getElementById('ecf-assistant-window');
            const menu = document.getElementById('mobile-menu');
            if (menu) menu.classList.add('hidden');
            if (win) {
                win.classList.remove('hidden');
                const body = document.getElementById('ecf-chat-messages');
                if (body) body.scrollTop = body.scrollHeight;
            }
        }

        function toggleAssistant() {
            const win = document.getElementById('ecf-assistant-window');
            if (win) {
                win.classList.toggle('hidden');
                const body = document.getElementById('ecf-chat-messages');
                if (body && !win.classList.contains('hidden')) {
                    body.scrollTop = body.scrollHeight;
                }
            }
        }

        function appendChatBubble(htmlText, sender = 'bot') {
            const body = document.getElementById('ecf-chat-messages');
            if (!body) return;
            const bubble = document.createElement('div');
            if (sender === 'user') {
                bubble.className = 'ml-auto max-w-[85%] bg-[#DCF8C6] text-slate-900 px-3.5 py-2.5 rounded-2xl rounded-tr-sm shadow-sm leading-relaxed';
            } else {
                bubble.className = 'mr-auto max-w-[90%] bg-white text-slate-800 px-3.5 py-2.5 rounded-2xl rounded-tl-sm shadow-sm leading-relaxed border border-slate-100';
            }
            bubble.innerHTML = htmlText;
            body.appendChild(bubble);
            body.scrollTop = body.scrollHeight;
        }

        function updateWhatsAppAgentLink() {
            const btn = document.getElementById('ecf-whatsapp-agent-btn');
            if (!btn) return;
            const summaryLines = [
                'Hola Entre Canales y Flores, vengo del Asistente Virtual de su página web y me gustaría hablar con un agente turístico.',
                `• Perfil de viaje: ${assistantState.profileLabel}`,
                `• Día / Afluencia: ${assistantState.crowdLabel}`,
                `• Ruta sugerida: ${assistantState.recommendedRoute}`,
                `• Embarcadero recomendado: ${assistantState.recommendedPier}`
            ];
            if (assistantState.lastQuestion) {
                summaryLines.push(`• Consulta adicional: ${assistantState.lastQuestion}`);
            }
            const encoded = encodeURIComponent(summaryLines.join('\n'));
            btn.href = `https://wa.me/525574173027?text=${encoded}`;
        }

        function renderStepOptions() {
            const box = document.getElementById('ecf-chat-options');
            if (!box) return;

            if (assistantState.step === 1) {
                box.innerHTML = `
                    <span class="w-full text-[10px] font-extrabold uppercase tracking-wider text-slate-400 px-1">Paso 1 de 2 · Elige tu grupo:</span>
                    <button type="button" onclick="selectAssistantProfile('familia')" class="px-2.5 py-1.5 rounded-full bg-white hover:bg-emerald-50 text-slate-800 border border-slate-300 text-[11px] font-bold shadow-xs transition">👨‍👩‍👧‍👦 Familia (con niños)</button>
                    <button type="button" onclick="selectAssistantProfile('amigos')" class="px-2.5 py-1.5 rounded-full bg-white hover:bg-amber-50 text-slate-800 border border-slate-300 text-[11px] font-bold shadow-xs transition">🍻 Grupo de amigos</button>
                    <button type="button" onclick="selectAssistantProfile('pareja')" class="px-2.5 py-1.5 rounded-full bg-white hover:bg-pink-50 text-slate-800 border border-slate-300 text-[11px] font-bold shadow-xs transition">💑 Pareja</button>
                    <button type="button" onclick="selectAssistantProfile('extranjero')" class="px-2.5 py-1.5 rounded-full bg-white hover:bg-teal-50 text-slate-800 border border-slate-300 text-[11px] font-bold shadow-xs transition">🌎 Turista extranjero</button>
                `;
            } else if (assistantState.step === 2) {
                box.innerHTML = `
                    <span class="w-full text-[10px] font-extrabold uppercase tracking-wider text-slate-400 px-1">Paso 2 de 2 · ¿Qué día vienes?</span>
                    <button type="button" onclick="selectAssistantCrowd('baja')" class="px-2.5 py-1.5 rounded-full bg-emerald-50 hover:bg-emerald-100 text-emerald-900 border border-emerald-300 text-[11px] font-bold transition">🟢 Entre semana (Lun–Jue)</button>
                    <button type="button" onclick="selectAssistantCrowd('media')" class="px-2.5 py-1.5 rounded-full bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-300 text-[11px] font-bold transition">🟡 Fin de semana regular</button>
                    <button type="button" onclick="selectAssistantCrowd('alta')" class="px-2.5 py-1.5 rounded-full bg-red-50 hover:bg-red-100 text-red-900 border border-red-300 text-[11px] font-bold transition">🔴 Temporada alta / Puente</button>
                `;
            } else {
                box.innerHTML = `
                    <button type="button" onclick="askQuickTopic('saturacion')" class="px-2.5 py-1 rounded-full bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 text-[11px] font-semibold transition">🚦 Ver desvíos Dijkstra</button>
                    <button type="button" onclick="askQuickTopic('precios')" class="px-2.5 py-1 rounded-full bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 text-[11px] font-semibold transition">💵 Efectivo y precios</button>
                    <button type="button" onclick="resetAssistantChat()" class="px-2.5 py-1 rounded-full bg-xochiTeal-50 hover:bg-xochiTeal-100 text-xochiTeal-800 border border-xochiTeal-300 text-[11px] font-bold transition">🔄 Nuevo diagnóstico</button>
                `;
            }
        }

        function selectAssistantProfile(key) {
            const meta = PROFILE_META[key];
            if (!meta) return;
            assistantState.profileKey = key;
            assistantState.profileLabel = meta.label;
            assistantState.step = 2;

            appendChatBubble(meta.label, 'user');
            updateWhatsAppAgentLink();

            setTimeout(() => {
                let extraNote = '';
                if (key === 'familia') {
                    extraNote = '<br><span class="text-[11px] text-amber-800 font-semibold">🔒 Nota: Bloquearemos automáticamente la Ruta 1 (bares y pulquerías) para cuidar el ambiente familiar.</span>';
                }
                appendChatBubble(`¡Excelente! Ahora dime: <strong>¿qué día planeas venir a Xochimilco?</strong> Así calculo el nivel de saturación.${extraNote}`, 'bot');
                renderStepOptions();
            }, 260);
        }

        function selectAssistantCrowd(key) {
            const crowd = CROWD_META[key];
            if (!crowd) return;
            assistantState.crowdKey = key;
            assistantState.crowdLabel = crowd.label;
            assistantState.step = 3;

            appendChatBubble(crowd.label, 'user');

            // Lógica de diagnóstico de ruta, saturación, desvíos Dijkstra y embarcadero
            const pKey = assistantState.profileKey || 'amigos';
            let routeTitle = '';
            let pier = '';
            let detourText = '';
            let budgetText = '';
            let filterTarget = 'all';

            if (pKey === 'familia') {
                filterTarget = 'family';
                if (key === 'alta') {
                    routeTitle = 'Ruta 3 · Día 3: Naturaleza y relax (o Ruta 2 Cultural)';
                    pier = 'Embarcadero Cuemanco o Fernando Celada';
                    detourText = 'En temporada alta evitamos Nuevo Nativitas y <strong>Bosque de Nativitas (80% sat.)</strong> redirigiendo por <em>Parque Ecológico, Rest. Los Manantiales y Madre Selva</em>.';
                } else if (key === 'media') {
                    routeTitle = 'Ruta 2 · Día 2: Cultural y gastronómica';
                    pier = 'Embarcadero Fernando Celada o Cuemanco';
                    detourText = 'Recorrido ideal para niños por <em>Museo Arqueológico, Catedral, Mercado Principal y Museo Dolores Olmedo</em> (omitiendo la parada nocturna).';
                } else {
                    routeTitle = 'Ruta 2 (Cultural) o Ruta 3 (Naturaleza y relax)';
                    pier = 'Embarcadero Nuevo Nativitas o Cuemanco';
                    detourText = 'Entre semana tienes flujo fluido (<45% sat.) en todos los museos, chinampas y viveros sin filas.';
                }
                budgetText = '$932 MXN / persona (más $750 MXN/hr por trajinera compartida)';
            } else if (pKey === 'amigos') {
                if (key === 'alta') {
                    routeTitle = 'Ruta 1 · Día 1: Echar relajo (con desvío anti-saturación)';
                    pier = 'Embarcadero Nuevo Nativitas (llegar antes de 10:30 AM) o Fernando Celada';
                    detourText = '<strong>Desvío Dijkstra activo:</strong> evitamos <em>Calle del Mercado (90% sat.)</em> pasando directo de Carnitas San Marcos hacia <em>Pulque Bämby / La Botijona y Las Peceras Bar</em>.';
                    filterTarget = 'adults';
                } else if (key === 'media') {
                    routeTitle = 'Ruta 1 · Día 1: Echar relajo';
                    pier = 'Embarcadero Nuevo Nativitas';
                    detourText = 'Evita <em>Calle del Mercado</em> entre 2:00 PM y 5:00 PM desviando hacia <em>Pulque Bämby / La Botijona Pulcata</em>.';
                    filterTarget = 'adults';
                } else {
                    routeTitle = 'Ruta 1 · Día 1: Echar relajo';
                    pier = 'Embarcadero Nuevo Nativitas';
                    detourText = 'Baja saturación (<45%): puedes disfrutar Chinampa Onkali, trajinera con música y pulquerías sin espera.';
                    filterTarget = 'adults';
                }
                budgetText = '$1,086 MXN / persona en efectivo';
            } else if (pKey === 'pareja') {
                if (key === 'alta') {
                    routeTitle = 'Ruta 3 · Día 3: Naturaleza y relax';
                    pier = 'Embarcadero Cuemanco';
                    detourText = 'Evita aglomeraciones desviando de <em>Bosque de Nativitas (80% sat.)</em> hacia <em>Cafetería El Monte Negro, Rest. Los Manantiales y Ahuehuete El Sabino</em>.';
                    filterTarget = 'family';
                } else {
                    routeTitle = 'Ruta 2 (Cultural) o Ruta 3 (Naturaleza y relax)';
                    pier = 'Embarcadero Cuemanco o Fernando Celada';
                    detourText = 'Ambiente romántico y tranquilo en canales ecológicos, cafés locales y Museo Dolores Olmedo.';
                    filterTarget = 'family';
                }
                budgetText = '$932 MXN / persona en efectivo';
            } else {
                // Turista extranjero
                routeTitle = 'Ruta 2 · Día 2: Cultural y gastronómica';
                pier = key === 'alta' ? 'Embarcadero Fernando Celada o Cuemanco' : 'Embarcadero Nuevo Nativitas o Fernando Celada';
                detourText = 'Combina patrimonio UNESCO: <em>Catedral de San Bernardino, Mercado Principal, Museo Dolores Olmedo</em> y trajinera tradicional.';
                budgetText = '$932 MXN / persona (llevar billetes chicos en MXN)';
                filterTarget = 'family';
            }

            assistantState.recommendedRoute = routeTitle;
            assistantState.recommendedPier = pier;
            updateWhatsAppAgentLink();
            filterRoutes(filterTarget);

            setTimeout(() => {
                const summaryCard = `
                    <div class="space-y-2">
                        <div class="flex items-center justify-between gap-1 pb-1.5 border-b border-slate-200">
                            <span class="font-extrabold text-xochiTeal-700 uppercase text-[11px]">📊 Diagnóstico Listo</span>
                            <span class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-800 text-[10px] font-bold">${crowd.status}</span>
                        </div>
                        <p><strong>🧭 Ruta recomendada:</strong> <span class="text-mexicanPink-700 font-bold">${routeTitle}</span></p>
                        <p><strong>⚓ Embarcadero sugerido:</strong> ${pier}</p>
                        <p><strong>⚡ Optimización de ruta:</strong> ${detourText}</p>
                        <p><strong>💵 Efectivo sugerido:</strong> ${budgetText}</p>
                        <div class="pt-1.5">
                            <a href="${document.getElementById('ecf-whatsapp-agent-btn').href}" target="_blank" rel="noopener noreferrer" class="block w-full text-center py-2 px-3 rounded-xl bg-whatsapp-600 hover:bg-whatsapp-500 text-white font-bold text-xs shadow-sm transition">
                                💬 Enviar este plan a un agente en WhatsApp →
                            </a>
                        </div>
                    </div>
                `;
                appendChatBubble(summaryCard, 'bot');
                renderStepOptions();
            }, 320);
        }

        function askQuickTopic(topic) {
            if (topic === 'saturacion') {
                handleUserText('¿Cuáles son los puntos más saturados y cómo evitarlos?');
            } else if (topic === 'precios') {
                handleUserText('¿Cuánto efectivo debo llevar y cuánto cuesta la trajinera?');
            }
        }

        function handleAssistantForm(event) {
            event.preventDefault();
            const input = document.getElementById('ecf-chat-input');
            if (!input) return;
            const text = input.value.trim();
            if (!text) return;
            input.value = '';
            handleUserText(text);
        }

        function handleUserText(text) {
            assistantState.lastQuestion = text;
            appendChatBubble(text, 'user');
            updateWhatsAppAgentLink();

            const q = text.toLowerCase();
            let reply = '';

            if (q.includes('satur') || q.includes('gente') || q.includes('lleno') || q.includes('desvio') || q.includes('desvío') || q.includes('dijkstra')) {
                reply = '🚦 <strong>Semáforo de Saturación:</strong> En fines de semana y puentes, <em>Embarcadero Nuevo Nativitas</em>, <em>Calle del Mercado (90%)</em> y <em>Bosque de Nativitas (80%)</em> tienen alta afluencia. Te recomendamos embarcar en <strong>Cuemanco</strong> o <strong>Fernando Celada</strong> y seguir nuestras 3 rutas optimizadas.';
            } else if (q.includes('precio') || q.includes('costo') || q.includes('trajinera') || q.includes('efectivo') || q.includes('cuanto') || q.includes('cuánto')) {
                reply = '💵 <strong>Precios Oficiales 2026:</strong> La trajinera cuesta <strong>$750 MXN/hora por lancha</strong> (hasta 18 personas). Lleva entre <strong>$500 y $1,086 MXN por persona en efectivo</strong> (billetes chicos) para comida en el mercado ($90–$180), pulque ($50–$90) o mariachi ($180–$280/canción).';
            } else if (q.includes('niño') || q.includes('nino') || q.includes('familia')) {
                reply = '👨‍👩‍👧‍👦 <strong>Plan Familiar:</strong> Si viajas con niños, evita la Ruta 1 (bares y pulquerías) y elige la <strong>Ruta 2 (Cultural y gastronómica)</strong> o la <strong>Ruta 3 (Naturaleza y relax)</strong>.';
            } else if (q.includes('mapa') || q.includes('ruta')) {
                reply = '🗺️ Puedes ver todas las paradas, horarios y desvíos en vivo dentro de nuestro <a href="https://sites.google.com/view/entrecanalesyfloresmaps/full-page-embed" target="_blank" rel="noopener noreferrer" class="text-xochiTeal-700 font-bold underline">Mapa Interactivo de Xochimilco</a> o usar el botón verde de abajo para que un agente te asesore por WhatsApp.';
            } else if (q.includes('llegar') || q.includes('metro') || q.includes('tren') || q.includes('uber')) {
                reply = '🚆 <strong>Cómo llegar:</strong> Toma Metro Línea 2 hasta Tasqueña y transborda al Tren Ligero hasta terminal Xochimilco ($16 MXN ida y vuelta), o pide Uber/DiDi directo a <em>Embarcadero Nuevo Nativitas</em> o <em>Cuemanco</em>.';
            } else {
                reply = 'Con gusto un asesor de <strong>Entre Canales y Flores</strong> te responde al momento. Haz clic en el botón verde <strong>"Hablar con un agente turístico por WhatsApp"</strong> de abajo y tu mensaje irá listo con tus datos.';
            }

            setTimeout(() => {
                appendChatBubble(reply, 'bot');
            }, 280);
        }

        function resetAssistantChat() {
            assistantState.step = 1;
            assistantState.profileKey = null;
            assistantState.profileLabel = 'Sin definir';
            assistantState.crowdKey = null;
            assistantState.crowdLabel = 'Sin definir';
            assistantState.recommendedRoute = 'Por definir';
            assistantState.recommendedPier = 'Nuevo Nativitas / Cuemanco';
            assistantState.lastQuestion = '';

            const body = document.getElementById('ecf-chat-messages');
            if (body) body.innerHTML = '';
            appendChatBubble('¡Hola! 👋 Soy el asistente de <strong>Entre Canales y Flores</strong>. Te ayudo a revisar la <strong>saturación en Xochimilco</strong> y elegir la <strong>ruta más óptima</strong>.<br><br>Para empezar, <strong>¿con quién viajas?</strong>', 'bot');
            renderStepOptions();
            updateWhatsAppAgentLink();
        }

        // Inicializar el asistente al cargar la página
        window.addEventListener('DOMContentLoaded', () => {
            resetAssistantChat();
        });
    </script>
</body>
</html></selection-tag>
