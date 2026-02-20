<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mohammad Kadafi Atthoillah - Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        primary: '#0f172a',
                        secondary: '#1e293b',
                        accent: '#06b6d4',
                        'accent-hover': '#0891b2',
                        'whatsapp': '#25D366',
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'spin-slow': 'spin 12s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-20px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background: #0f172a;
            overflow-x: hidden;
        }
        
        .gradient-text {
            background: linear-gradient(135deg, #06b6d4 0%, #8b5cf6 50%, #ec4899 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .gradient-border {
            position: relative;
            background: linear-gradient(135deg, #1e293b, #1e293b) padding-box,
                        linear-gradient(135deg, #06b6d4, #8b5cf6, #ec4899) border-box;
            border: 2px solid transparent;
        }
        
        .skill-tag {
            transition: all 0.3s ease;
        }
        
        .skill-tag:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(6, 182, 212, 0.4);
        }
        
        .contact-btn {
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
        }
        
        .contact-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }
        
        .contact-btn:hover::before {
            left: 100%;
        }
        
        .bg-grid {
            background-image: radial-gradient(circle at 1px 1px, rgba(255,255,255,0.05) 1px, transparent 0);
            background-size: 40px 40px;
        }
        
        .blob {
            position: absolute;
            filter: blur(80px);
            opacity: 0.4;
            z-index: -1;
        }
        
        .typing-effect::after {
            content: '|';
            animation: blink 1s infinite;
        }
        
        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }

        .whatsapp-btn {
            animation: whatsapp-pulse 2s infinite;
        }

        @keyframes whatsapp-pulse {
            0% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(37, 211, 102, 0); }
            100% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0); }
        }

        /* Portfolio Gallery Styles */
        .portfolio-item {
            position: relative;
            overflow: hidden;
            border-radius: 1rem;
            cursor: pointer;
        }

        .portfolio-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(15, 23, 42, 0.95) 0%, rgba(15, 23, 42, 0.7) 50%, transparent 100%);
            opacity: 0;
            transition: all 0.4s ease;
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 1.5rem;
        }

        .portfolio-item:hover .portfolio-overlay {
            opacity: 1;
        }

        .portfolio-item:hover img {
            transform: scale(1.1);
        }

        .portfolio-item img {
            transition: transform 0.6s ease;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .skill-card {
            transition: all 0.4s ease;
        }

        .skill-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px -5px rgba(6, 182, 212, 0.3);
        }

        .detail-section {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-out;
        }

        .detail-section.active {
            max-height: 2000px;
        }

        .tech-badge {
            transition: all 0.2s ease;
        }

        .tech-badge:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(6, 182, 212, 0.3);
        }

        /* NEW: Timeline Styles */
        .timeline-line {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 100%;
            background: linear-gradient(to bottom, #06b6d4, #8b5cf6, #ec4899);
        }

        .timeline-dot {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 16px;
            height: 16px;
            background: #06b6d4;
            border-radius: 50%;
            border: 4px solid #0f172a;
            box-shadow: 0 0 0 2px #06b6d4;
        }

        /* NEW: Testimonial Card */
        .testimonial-card {
            transition: all 0.3s ease;
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px -5px rgba(139, 92, 246, 0.3);
        }

        /* NEW: Stats Counter Animation */
        .stat-number {
            font-variant-numeric: tabular-nums;
        }

        /* NEW: Lightbox */
        .lightbox {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.95);
            z-index: 100;
            display: none;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .lightbox.active {
            display: flex;
            opacity: 1;
        }

        .lightbox img {
            max-width: 90%;
            max-height: 90%;
            object-fit: contain;
            border-radius: 1rem;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }

        /* NEW: Scroll Progress Bar */
        .scroll-progress {
            position: fixed;
            top: 0;
            left: 0;
            height: 3px;
            background: linear-gradient(90deg, #06b6d4, #8b5cf6, #ec4899);
            z-index: 1000;
            transition: width 0.1s;
        }

        /* NEW: Skill Progress Bar */
        .skill-progress {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 9999px;
            overflow: hidden;
        }

        .skill-progress-bar {
            height: 100%;
            border-radius: 9999px;
            background: linear-gradient(90deg, #06b6d4, #8b5cf6);
            transition: width 1.5s ease-out;
        }

        /* NEW: Floating Particles */
        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(6, 182, 212, 0.5);
            border-radius: 50%;
            pointer-events: none;
            animation: float-particle 10s infinite linear;
        }

        @keyframes float-particle {
            0% {
                transform: translateY(100vh) translateX(0);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) translateX(100px);
                opacity: 0;
            }
        }

        /* NEW: 3D Card Effect */
        .card-3d {
            transform-style: preserve-3d;
            transition: transform 0.1s ease;
        }

        /* NEW: Text Scramble Effect */
        .scramble-text {
            display: inline-block;
        }

        /* NEW: Achievement Badge */
        .achievement-badge {
            position: relative;
            overflow: hidden;
        }

        .achievement-badge::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.1), transparent);
            transform: rotate(45deg);
            transition: all 0.5s;
            opacity: 0;
        }

        .achievement-badge:hover::before {
            animation: shine 0.5s ease-in-out;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); opacity: 0; }
            50% { opacity: 1; }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); opacity: 0; }
        }
    </style>
</head>
<body class="text-gray-100 min-h-screen relative">

    <!-- NEW: Scroll Progress Bar -->
    <div class="scroll-progress" id="scrollProgress" style="width: 0%"></div>

    <!-- Background Effects -->
    <div class="fixed inset-0 bg-grid pointer-events-none"></div>
    <div class="blob bg-cyan-500 w-96 h-96 rounded-full top-0 left-0 animate-pulse-slow"></div>
    <div class="blob bg-purple-500 w-96 h-96 rounded-full bottom-0 right-0 animate-pulse-slow" style="animation-delay: 2s;"></div>
    <div class="blob bg-pink-500 w-64 h-64 rounded-full top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 animate-pulse-slow" style="animation-delay: 4s;"></div>

    <!-- NEW: Floating Particles Container -->
    <div id="particles" class="fixed inset-0 pointer-events-none z-0"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 glass-card border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="font-display font-bold text-xl tracking-tight">
                    <span class="gradient-text">Kadafi</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="hover:text-accent transition-colors">Beranda</a>
                    <a href="#about" class="hover:text-accent transition-colors">Tentang</a>
                    <a href="#skills" class="hover:text-accent transition-colors">Keahlian</a>
                    <a href="#experience" class="hover:text-accent transition-colors">Pengalaman</a>
                    <a href="#testimonials" class="hover:text-accent transition-colors">Testimoni</a>
                    <a href="#contact" class="hover:text-accent transition-colors">Kontak</a>
                </div>
                <button onclick="toggleMobileMenu()" class="md:hidden text-2xl">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
        <div id="mobile-menu" class="hidden md:hidden glass-card border-t border-white/10">
            <div class="px-4 pt-2 pb-4 space-y-2">
                <a href="#home" class="block py-2 hover:text-accent">Beranda</a>
                <a href="#about" class="block py-2 hover:text-accent">Tentang</a>
                <a href="#skills" class="block py-2 hover:text-accent">Keahlian</a>
                <a href="#experience" class="block py-2 hover:text-accent">Pengalaman</a>
                <a href="#testimonials" class="block py-2 hover:text-accent">Testimoni</a>
                <a href="#contact" class="block py-2 hover:text-accent">Kontak</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="min-h-screen flex items-center justify-center relative pt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-6 animate-fade-in">
                <div class="inline-flex items-center space-x-2 px-4 py-2 rounded-full glass-card text-sm text-accent border border-accent/30 cursor-pointer hover:bg-accent/10 transition-colors" onclick="showAvailabilityModal()">
                    <span class="w-2 h-2 bg-accent rounded-full animate-pulse"></span>
                    <span id="availability-text">Tersedia untuk proyek baru</span>
                </div>
                
                <h1 class="font-display text-5xl md:text-7xl font-bold leading-tight">
                    Mohammad<br>
                    <span class="gradient-text scramble-text" id="name-text">Kadafi</span><br>
                    Atthoillah
                </h1>
                
                <div class="h-8">
                    <p class="text-xl text-gray-400 typing-effect" id="typing-text"></p>
                </div>
                
                <p class="text-gray-400 text-lg max-w-lg">
                    Profesional kreatif dengan 5 tahun pengalaman dalam pengembangan web, desain arsitektur, dan solusi digital.
                </p>
                
                <div class="flex flex-wrap gap-4">
                    <a href="https://wa.me/qr/KSSYLLEGK4DDL1" target="_blank" class="contact-btn whatsapp-btn px-8 py-4 bg-[#25D366] hover:bg-[#128C7E] rounded-full font-semibold text-white shadow-lg shadow-green-500/25 flex items-center gap-2">
                        <i class="fab fa-whatsapp text-xl"></i>
                        Chat WhatsApp
                    </a>
                    <a href="#skills" class="px-8 py-4 glass-card hover:border-accent/50 rounded-full font-semibold transition-all border border-white/10 group">
                        Lihat Portfolio
                        <i class="fas fa-arrow-right ml-2 group-hover:translate-x-1 transition-transform"></i>
                    </a>
                </div>

                <!-- NEW: Quick Stats -->
                <div class="flex gap-8 pt-4">
                    <div>
                        <div class="text-2xl font-bold text-accent stat-number" data-target="50">0</div>
                        <div class="text-sm text-gray-400">Proyek</div>
                    </div>
                    <div>
                        <div class="text-2xl font-bold text-purple-400 stat-number" data-target="30">0</div>
                        <div class="text-sm text-gray-400">Klien</div>
                    </div>
                    <div>
                        <div class="text-2xl font-bold text-pink-400 stat-number" data-target="5">0</div>
                        <div class="text-sm text-gray-400">Tahun</div>
                    </div>
                </div>
            </div>
            
            <div class="relative flex justify-center">
                <div class="relative w-80 h-80 md:w-96 md:h-96 card-3d" id="hero-card">
                    <div class="absolute inset-0 gradient-border rounded-full animate-spin-slow"></div>
                    <div class="absolute inset-4 bg-gradient-to-br from-cyan-500/20 to-purple-500/20 rounded-full backdrop-blur-xl flex items-center justify-center animate-float">
                        <div class="text-center">
                            <div class="text-6xl font-display font-bold gradient-text">5+</div>
                            <div class="text-sm text-gray-400 mt-2">Tahun Pengalaman</div>
                        </div>
                    </div>
                    <div class="absolute -top-4 -right-4 w-16 h-16 glass-card rounded-2xl flex items-center justify-center animate-float" style="animation-delay: 1s;">
                        <i class="fas fa-code text-2xl text-cyan-400"></i>
                    </div>
                    <div class="absolute -bottom-4 -left-4 w-16 h-16 glass-card rounded-2xl flex items-center justify-center animate-float" style="animation-delay: 2s;">
                        <i class="fas fa-building text-2xl text-purple-400"></i>
                    </div>
                    <div class="absolute top-1/2 -right-8 w-16 h-16 glass-card rounded-2xl flex items-center justify-center animate-float" style="animation-delay: 3s;">
                        <i class="fas fa-paint-brush text-2xl text-pink-400"></i>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <i class="fas fa-chevron-down text-2xl text-gray-500"></i>
        </div>
    </section>

    <!-- NEW: Experience Timeline Section -->
    <section id="experience" class="py-24 relative overflow-hidden">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="font-display text-4xl font-bold mb-4">
                    Perjalanan <span class="gradient-text">Karir</span>
                </h2>
                <p class="text-gray-400">5 Tahun pengalaman profesional yang berkesan</p>
            </div>

            <div class="relative">
                <div class="timeline-line"></div>
                
                <!-- Timeline Item 1 -->
                <div class="relative mb-12 md:mb-0 md:h-48">
                    <div class="timeline-dot top-0"></div>
                    <div class="md:w-5/12 md:ml-auto md:pl-8 ml-8 md:ml-0">
                        <div class="glass-card p-6 rounded-2xl border border-white/10 hover:border-cyan-500/50 transition-all group">
                            <div class="flex items-center gap-3 mb-2">
                                <span class="px-3 py-1 bg-cyan-500/20 text-cyan-400 rounded-full text-xs font-semibold">2021 - Sekarang</span>
                                <span class="text-gray-500 text-sm">Full Time</span>
                            </div>
                            <h3 class="font-bold text-xl mb-2 group-hover:text-cyan-400 transition-colors">Lead Web Developer</h3>
                            <p class="text-gray-400 text-sm mb-3">Memimpin tim pengembangan untuk berbagai proyek enterprise dan startup teknologi.</p>
                            <div class="flex gap-2">
                                <span class="text-xs text-cyan-400">React</span>
                                <span class="text-xs text-gray-500">•</span>
                                <span class="text-xs text-cyan-400">Node.js</span>
                                <span class="text-xs text-gray-500">•</span>
                                <span class="text-xs text-cyan-400">AWS</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Timeline Item 2 -->
                <div class="relative mb-12 md:mb-0 md:h-48">
                    <div class="timeline-dot top-0"></div>
                    <div class="md:w-5/12 md:mr-auto md:pr-8 md:text-right ml-8 md:ml-0">
                        <div class="glass-card p-6 roun
