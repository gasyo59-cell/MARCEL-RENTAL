# MARCEL-RENTAL
[gaspol_motorent_rental_motor_modern.html](https://github.com/user-attachments/files/36581324/gaspol_motorent_rental_motor_modern.html)
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GasPol MotoRent — Rental Motor Modern, Cepat &amp; Terpercaya</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                        display: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        slateDark: '#0f172a',
                        slateCard: '#1e293b',
                        brand: {
                            orange: '#f97316',
                            amber: '#f59e0b',
                            hover: '#ea580c',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom subtle animations and polish */
        body {
            background-color: #f8fafc;
            color: #0f172a;
        }
        .hero-pattern {
            background-color: #0f172a;
            background-image: radial-gradient(rgba(249, 115, 22, 0.16) 1px, transparent 1px);
            background-size: 28px 28px;
        }
        .motor-card {
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease;
        }
        .motor-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 30px -10px rgba(15, 23, 42, 0.14);
        }
        .modal-enter {
            animation: modalFadeIn 0.22s cubic-bezier(0.16, 1, 0.3, 1);
        }
        @keyframes modalFadeIn {
            from { opacity: 0; transform: scale(0.96) translateY(8px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        /* Hide scrollbar for category pills on mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-brand-orange selection:text-white">

    <!-- 1. STICKY RESPONSIVE NAVBAR -->
    <header class="sticky top-0 z-40 bg-slateDark/95 backdrop-blur-md border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
            <!-- Brand Logo -->
            <a href="#" class="flex items-center gap-2.5 group">
                <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber flex items-center justify-center text-white shadow-lg shadow-orange-500/25">
                    <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                    </svg>
                </div>
                <div class="leading-tight">
                    <span class="font-display font-extrabold text-lg sm:text-xl tracking-tight text-white">GasPol<span class="text-brand-orange">.</span></span>
                    <span class="block text-[10px] font-semibold uppercase tracking-widest text-slate-400">MotoRent</span>
                </div>
            </a>

            <!-- Desktop Navigation -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
                <a href="#katalog" class="hover:text-white transition-colors">Katalog</a>
                <a href="#keunggulan" class="hover:text-white transition-colors">Keunggulan</a>
                <a href="#cara-sewa" class="hover:text-white transition-colors">Cara Sewa</a>
                <a href="#syarat" class="hover:text-white transition-colors">Syarat</a>
            </nav>

            <!-- CTA & Mobile Toggle -->
            <div class="flex items-center gap-3">
                <a href="#katalog" class="hidden sm:inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-brand-orange to-brand-amber hover:from-brand-hover hover:to-brand-orange text-white text-sm font-bold shadow-lg shadow-orange-500/25 transition-all">
                    Sewa Sekarang
                </a>
                <button id="mobile-menu-btn" class="md:hidden p-2 rounded-xl bg-white/10 text-white hover:bg-white/20 transition-colors" aria-label="Buka Menu">
                    <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                    <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-slateDark border-t border-white/10 px-4 py-4 space-y-2">
            <a href="#katalog" class="mobile-link block px-4 py-2.5 rounded-xl text-slate-200 hover:bg-white/10 font-medium">Katalog Motor</a>
            <a href="#keunggulan" class="mobile-link block px-4 py-2.5 rounded-xl text-slate-200 hover:bg-white/10 font-medium">Keunggulan</a>
            <a href="#cara-sewa" class="mobile-link block px-4 py-2.5 rounded-xl text-slate-200 hover:bg-white/10 font-medium">Cara Sewa</a>
            <a href="#syarat" class="mobile-link block px-4 py-2.5 rounded-xl text-slate-200 hover:bg-white/10 font-medium">Syarat &amp; Ketentuan</a>
            <a href="#katalog" class="mobile-link block text-center mt-2 px-4 py-3 rounded-xl bg-gradient-to-r from-brand-orange to-brand-amber text-white font-bold">Sewa Sekarang</a>
        </div>
    </header>

    <!-- 2. HERO SECTION & QUICK SEARCH BAR -->
    <section class="hero-pattern relative overflow-hidden text-white pt-14 pb-20 sm:pt-20 sm:pb-28">
        <!-- Decorative Ambient Glow -->
        <div class="absolute -top-24 right-0 w-96 h-96 bg-brand-orange/20 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 -left-24 w-80 h-80 bg-brand-amber/15 rounded-full blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="max-w-3xl mx-auto text-center">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 border border-white/15 text-xs font-semibold text-brand-amber mb-6">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    Armada Terawat • Bisa Antar-Jemput 24 Jam
                </div>

                <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-[1.12] mb-5">
                    Gas ke Mana Aja Tanpa Ribet dengan <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-orange to-brand-amber">GasPol MotoRent</span>
                </h1>

                <p class="text-base sm:text-lg text-slate-300 leading-relaxed max-w-2xl mx-auto mb-10">
                    Sewa motor harian &amp; mingguan dengan unit keluaran terbaru, performa prima, harga transparan, dan proses booking cepat langsung via WhatsApp.
                </p>
            </div>

            <!-- Quick Search / Filter Bar connected to Catalog & Booking Modal -->
            <div class="max-w-4xl mx-auto bg-white rounded-2xl p-3 sm:p-4 shadow-2xl shadow-black/40 border border-slate-200/80 text-slateDark">
                <form id="hero-search-form" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-3 items-end">
                    <div class="lg:col-span-4">
                        <label for="hero-keyword" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1.5 px-1">Cari Motor</label>
                        <input type="text" id="hero-keyword" placeholder="Contoh: NMAX, Beat, KLX..."
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-brand-orange focus:border-transparent">
                    </div>

                    <div class="lg:col-span-3">
                        <label for="hero-category" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1.5 px-1">Kategori</label>
                        <select id="hero-category" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-brand-orange focus:border-transparent">
                            <option value="Semua">Semua Kategori</option>
                            <option value="Matic">Matic</option>
                            <option value="Maxi">Maxi</option>
                            <option value="Trail/Sport">Trail / Sport</option>
                        </select>
                    </div>

                    <div class="lg:col-span-2">
                        <label for="hero-days" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1.5 px-1">Durasi</label>
                        <input type="number" id="hero-days" min="1" max="30" value="1"
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-orange focus:border-transparent">
                    </div>

                    <div class="lg:col-span-3">
                        <button type="submit" class="w-full py-2.5 px-5 rounded-xl bg-gradient-to-r from-brand-orange to-brand-amber hover:from-brand-hover hover:to-brand-orange text-white text-sm font-bold shadow-md shadow-orange-500/20 transition-all flex items-center justify-center gap-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                            </svg>
                            Cari Unit
                        </button>
                    </div>
                </form>
            </div>

            <!-- Quick Stats -->
            <div class="max-w-3xl mx-auto mt-10 grid grid-cols-3 gap-4 text-center">
                <div class="p-3 rounded-2xl bg-white/5 border border-white/10">
                    <p class="font-display font-extrabold text-xl sm:text-2xl text-brand-amber">50+</p>
                    <p class="text-[11px] sm:text-xs text-slate-400 font-medium mt-0.5">Unit Siap Pakai</p>
                </div>
                <div class="p-3 rounded-2xl bg-white/5 border border-white/10">
                    <p class="font-display font-extrabold text-xl sm:text-2xl text-brand-amber">4.9/5</p>
                    <p class="text-[11px] sm:text-xs text-slate-400 font-medium mt-0.5">Rating Penyewa</p>
                </div>
                <div class="p-3 rounded-2xl bg-white/5 border border-white/10">
                    <p class="font-display font-extrabold text-xl sm:text-2xl text-brand-amber">24 Jam</p>
                    <p class="text-[11px] sm:text-xs text-slate-400 font-medium mt-0.5">Hitung Sewa Fair</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. INTERACTIVE MOTORCYCLE CATALOG -->
    <section id="katalog" class="py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Section Header -->
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-widest text-brand-orange">Armada Kami</span>
                    <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-slateDark mt-1">Pilih Motor Favoritmu</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2">Harga sudah termasuk 2 helm SNI bersih &amp; 1 jas hujan standar.</p>
                </div>

                <!-- Real-time Catalog Search -->
                <div class="relative w-full md:w-72">
                    <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                    </svg>
                    <input type="text" id="catalog-search" placeholder="Cari tipe motor..."
                           class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-brand-orange focus:border-transparent shadow-sm">
                </div>
            </div>

            <!-- Category Filter Tabs -->
            <div id="category-tabs" class="flex items-center gap-2.5 overflow-x-auto no-scrollbar pb-2 mb-8">
                <button data-category="Semua" class="cat-tab active px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-slateDark text-white shadow-md">
                    Semua (7)
                </button>
                <button data-category="Matic" class="cat-tab px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-white text-slate-600 border border-slate-200 hover:border-brand-orange hover:text-brand-orange">
                    Matic
                </button>
                <button data-category="Maxi" class="cat-tab px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-white text-slate-600 border border-slate-200 hover:border-brand-orange hover:text-brand-orange">
                    Maxi
                </button>
                <button data-category="Trail/Sport" class="cat-tab px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-white text-slate-600 border border-slate-200 hover:border-brand-orange hover:text-brand-orange">
                    Trail / Sport
                </button>
            </div>

            <!-- Fleet Grid -->
            <div id="catalog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Cards rendered by JavaScript -->
            </div>

            <!-- Empty State -->
            <div id="empty-state" class="hidden bg-white rounded-2xl border border-slate-200 p-12 text-center shadow-sm">
                <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-orange-50 text-brand-orange flex items-center justify-center">
                    <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                </div>
                <h3 class="font-display font-bold text-lg text-slateDark">Motor tidak ditemukan</h3>
                <p class="text-sm text-slate-500 mt-1 mb-5">Coba ubah kata kunci pencarian atau pilih kategori lain.</p>
                <button onclick="resetCatalogFilters()" class="px-5 py-2.5 rounded-xl bg-slateDark hover:bg-brand-orange text-white text-sm font-bold transition-colors">
                    Reset Filter
                </button>
            </div>
        </div>
    </section>

    <!-- 5A. KEUNGGULAN LAYANAN -->
    <section id="keunggulan" class="py-16 sm:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-xs font-extrabold uppercase tracking-widest text-brand-orange">Kenapa GasPol?</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-slateDark mt-1">Keunggulan Layanan Kami</h2>
                <p class="text-slate-600 text-sm sm:text-base mt-2">Dirancang supaya perjalananmu lebih aman, nyaman, dan bebas drama.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-orange/50 transition-colors">
                    <div class="w-12 h-12 rounded-xl bg-orange-100 text-brand-orange flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="font-display font-bold text-lg text-slateDark mb-2">Servis Rutin Resmi</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">Setiap motor dicek rem, ban, oli, dan kelistrikan sebelum diserahkan ke penyewa.</p>
                </div>

                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-orange/50 transition-colors">
                    <div class="w-12 h-12 rounded-xl bg-orange-100 text-brand-orange flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="font-display font-bold text-lg text-slateDark mb-2">Proses Cepat 5 Menit</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">Booking langsung via WhatsApp tanpa registrasi berbelit. Langsung gas!</p>
                </div>

                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-orange/50 transition-colors">
                    <div class="w-12 h-12 rounded-xl bg-orange-100 text-brand-orange flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                        </svg>
                    </div>
                    <h3 class="font-display font-bold text-lg text-slateDark mb-2">Antar-Jemput Fleksibel</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">Tersedia layanan antar-jemput ke stasiun, terminal, hotel, atau kos area kota.</p>
                </div>

                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-orange/50 transition-colors">
                    <div class="w-12 h-12 rounded-xl bg-orange-100 text-brand-orange flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="font-display font-bold text-lg text-slateDark mb-2">Harga Jujur &amp; Jelas</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">Tidak ada biaya tersembunyi. Semua rincian sewa dan add-on dihitung otomatis.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 5B. CARA SEWA (STEP BY STEP) -->
    <section id="cara-sewa" class="py-16 sm:py-24 bg-slateDark text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-14">
                <span class="text-xs font-extrabold uppercase tracking-widest text-brand-amber">Mudah &amp; Praktis</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold mt-1">Cara Sewa Motor</h2>
                <p class="text-slate-400 text-sm sm:text-base mt-2">Cukup 4 langkah singkat untuk mulai perjalananmu.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="relative p-6 rounded-2xl bg-slateCard border border-white/10">
                    <span class="inline-flex w-10 h-10 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber font-display font-extrabold text-white items-center justify-center mb-4">01</span>
                    <h3 class="font-display font-bold text-lg mb-2">Pilih Unit</h3>
                    <p class="text-sm text-slate-400 leading-relaxed">Cari motor sesuai kebutuhan di katalog, lalu klik tombol <strong class="text-white">Sewa Motor Ini</strong>.</p>
                </div>

                <div class="relative p-6 rounded-2xl bg-slateCard border border-white/10">
                    <span class="inline-flex w-10 h-10 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber font-display font-extrabold text-white items-center justify-center mb-4">02</span>
                    <h3 class="font-display font-bold text-lg mb-2">Isi Form Booking</h3>
                    <p class="text-sm text-slate-400 leading-relaxed">Tentukan tanggal mulai, durasi hari sewa, dan pilih add-on tambahan bila perlu.</p>
                </div>

                <div class="relative p-6 rounded-2xl bg-slateCard border border-white/10">
                    <span class="inline-flex w-10 h-10 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber font-display font-extrabold text-white items-center justify-center mb-4">03</span>
                    <h3 class="font-display font-bold text-lg mb-2">Konfirmasi WA</h3>
                    <p class="text-sm text-slate-400 leading-relaxed">Pesan otomatis terformat rapi ke WhatsApp admin untuk cek jadwal &amp; lokasi.</p>
                </div>

                <div class="relative p-6 rounded-2xl bg-slateCard border border-white/10">
                    <span class="inline-flex w-10 h-10 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber font-display font-extrabold text-white items-center justify-center mb-4">04</span>
                    <h3 class="font-display font-bold text-lg mb-2">Serah Terima &amp; Gas!</h3>
                    <p class="text-sm text-slate-400 leading-relaxed">Tunjukkan dokumen asli, bayar di tempat (Tunai/QRIS/Transfer), motor langsung jalan.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 5C. SYARAT & KETENTUAN -->
    <section id="syarat" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-xs font-extrabold uppercase tracking-widest text-brand-orange">Informasi Penting</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-slateDark mt-1">Syarat &amp; Ketentuan</h2>
                <p class="text-slate-600 text-sm sm:text-base mt-2">Demi kenyamanan dan keamanan bersama selama masa penyewaan.</p>
            </div>

            <div class="grid md:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                    <h3 class="font-display font-bold text-lg text-slateDark mb-4 flex items-center gap-2.5">
                        <span class="w-8 h-8 rounded-lg bg-orange-100 text-brand-orange flex items-center justify-center text-sm font-extrabold">A</span>
                        Persyaratan Dokumen
                    </h3>
                    <ul class="space-y-3 text-sm text-slate-600">
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span><strong>e-KTP Asli</strong> yang masih berlaku (dititipkan sebagai jaminan).</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span><strong>SIM C Aktif</strong> milik penyewa untuk difoto saat verifikasi.</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span><strong>1 Dokumen Pendukung</strong> (KTM, ID Karyawan, NPWP, atau tiket kereta/hotel).</span>
                        </li>
                    </ul>
                </div>

                <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                    <h3 class="font-display font-bold text-lg text-slateDark mb-4 flex items-center gap-2.5">
                        <span class="w-8 h-8 rounded-lg bg-orange-100 text-brand-orange flex items-center justify-center text-sm font-extrabold">B</span>
                        Aturan Pemakaian
                    </h3>
                    <ul class="space-y-3 text-sm text-slate-600">
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span>Durasi sewa 1 hari = <strong>24 jam</strong>. Overtime dikenakan Rp 15.000/jam.</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span>Dilarang memindahtangankan atau menggadaikan unit motor.</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <span class="text-brand-orange font-bold mt-0.5">✓</span>
                            <span>Kerusakan akibat kelalaian penyewa ditanggung sesuai biaya bengkel resmi.</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 5D. FOOTER -->
    <footer class="bg-slateDark text-slate-300 pt-14 pb-8 border-t border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-10 border-b border-white/10">
                <!-- Brand -->
                <div class="lg:col-span-2">
                    <div class="flex items-center gap-2.5 mb-4">
                        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-brand-orange to-brand-amber flex items-center justify-center text-white">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                            </svg>
                        </div>
                        <span class="font-display font-extrabold text-xl text-white">GasPol<span class="text-brand-orange">.</span> MotoRent</span>
                    </div>
                    <p class="text-sm text-slate-400 leading-relaxed max-w-md">
                        Partner sewa motor modern dengan armada prima, pelayanan cepat, dan harga bersahabat untuk mobilitas liburan maupun kerja harianmu.
                    </p>
                </div>

                <!-- Contact Info -->
                <div>
                    <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-4">Kontak Kami</h4>
                    <ul class="space-y-2.5 text-sm text-slate-400">
                        <li>WA: <a href="https://wa.me/6281234567890" target="_blank" class="text-brand-amber hover:underline font-semibold">0812-3456-7890</a></li>
                        <li>Email: halo@gaspolmotorent.id</li>
                        <li>Jl. Merdeka Raya No. 88, Bandung, Jawa Barat</li>
                    </ul>
                </div>

                <!-- Operating Hours -->
                <div>
                    <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider mb-4">Jam Operasional</h4>
                    <ul class="space-y-2 text-sm text-slate-400">
                        <li class="flex justify-between"><span>Senin – Jumat</span> <span class="text-white font-medium">07.00 – 21.00</span></li>
                        <li class="flex justify-between"><span>Sabtu – Minggu</span> <span class="text-white font-medium">06.30 – 22.00</span></li>
                        <li class="text-xs text-brand-amber pt-1">Antar-jemput 24 jam (by booking H-1)</li>
                    </ul>
                </div>
            </div>

            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
                <p>&copy; 2026 GasPol MotoRent. All rights reserved.</p>
                <p>Built for fast &amp; reliable rides.</p>
            </div>
        </div>
    </footer>

    <!-- 4. INTERACTIVE BOOKING MODAL -->
    <div id="booking-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slateDark/75 backdrop-blur-sm overflow-y-auto">
        <div class="modal-enter relative w-full max-w-lg bg-white rounded-2xl shadow-2xl border border-slate-200 my-auto overflow-hidden">
            <!-- Modal Header -->
            <div class="bg-slateDark px-6 py-5 flex items-center justify-between">
                <div>
                    <p class="text-[11px] font-bold uppercase tracking-widest text-brand-amber">Form Booking Cepat</p>
                    <h3 id="modal-bike-name" class="font-display font-extrabold text-xl text-white mt-0.5">Yamaha NMAX</h3>
                </div>
                <button onclick="closeBookingModal()" class="p-2 rounded-xl bg-white/10 text-slate-300 hover:text-white hover:bg-white/20 transition-colors" aria-label="Tutup Modal">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>

            <!-- Modal Body -->
            <form id="booking-form" class="p-6 space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="book-name" class="block text-xs font-bold text-slateDark mb-1.5">Nama Lengkap *</label>
                        <input type="text" id="book-name" required placeholder="Contoh: Dimas Saputra"
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-orange">
                    </div>
                    <div>
                        <label for="book-date" class="block text-xs font-bold text-slateDark mb-1.5">Tanggal Mulai *</label>
                        <input type="date" id="book-date" required
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-orange">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="book-days" class="block text-xs font-bold text-slateDark mb-1.5">Durasi Sewa (Hari) *</label>
                        <input type="number" id="book-days" min="1" max="30" value="1" required
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-brand-orange">
                    </div>
                    <div>
                        <label for="book-price-info" class="block text-xs font-bold text-slateDark mb-1.5">Tarif Harian</label>
                        <input type="text" id="book-price-info" readonly
                               class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 border border-slate-200 text-sm font-semibold text-slate-600 cursor-not-allowed">
                    </div>
                </div>

                <!-- Optional Add-ons -->
                <div>
                    <p class="text-xs font-bold text-slateDark mb-2">Tambahan Add-On (Opsional)</p>
                    <div class="space-y-2">
                        <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 bg-slate-50 hover:border-brand-orange cursor-pointer transition-colors">
                            <span class="flex items-center gap-2.5 text-sm font-medium text-slateDark">
                                <input type="checkbox" id="addon-helmet" class="w-4 h-4 accent-brand-orange rounded">
                                Helm Ekstra
                            </span>
                            <span class="text-xs font-bold text-brand-orange">+Rp 15.000</span>
                        </label>
                        <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 bg-slate-50 hover:border-brand-orange cursor-pointer transition-colors">
                            <span class="flex items-center gap-2.5 text-sm font-medium text-slateDark">
                                <input type="checkbox" id="addon-raincoat" class="w-4 h-4 accent-brand-orange rounded">
                                Jas Hujan Ekstra
                            </span>
                            <span class="text-xs font-bold text-brand-orange">+Rp 10.000</span>
                        </label>
                        <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 bg-slate-50 hover:border-brand-orange cursor-pointer transition-colors">
                            <span class="flex items-center gap-2.5 text-sm font-medium text-slateDark">
                                <input type="checkbox" id="addon-delivery" class="w-4 h-4 accent-brand-orange rounded">
                                Antar-Jemput Unit (Area Kota)
                            </span>
                            <span class="text-xs font-bold text-brand-orange">+Rp 25.000</span>
                        </label>
                    </div>
                </div>

                <!-- Auto-Calculated Summary -->
                <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 space-y-1.5 text-sm">
                    <div class="flex justify-between text-slate-600">
                        <span id="calc-base-label">Sewa motor (1 hari)</span>
                        <span id="calc-base-val" class="font-medium">Rp 0</span>
                    </div>
                    <div class="flex justify-between text-slate-600">
                        <span>Total Add-On</span>
                        <span id="calc-addon-val" class="font-medium">Rp 0</span>
                    </div>
                    <div class="pt-2.5 mt-1 border-t border-slate-200 flex justify-between items-center">
                        <span class="font-display font-bold text-slateDark">Total Estimasi</span>
                        <span id="calc-total-val" class="font-display font-extrabold text-xl text-brand-orange">Rp 0</span>
                    </div>
                </div>

                <!-- Submit Button -->
                <div class="flex items-center justify-end gap-3 pt-1">
                    <button type="button" onclick="closeBookingModal()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-500 hover:text-slateDark hover:bg-slate-100 transition-colors">
                        Batal
                    </button>
                    <button type="submit" class="px-6 py-3 rounded-xl bg-gradient-to-r from-brand-orange to-brand-amber hover:from-brand-hover hover:to-brand-orange text-white text-sm font-bold shadow-lg shadow-orange-500/25 transition-all">
                        Pesan via WhatsApp
                    </button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // 7 Popular Indonesian Motorcycles Data
        const motorcycles = [
            {
                id: 1,
                name: 'Honda Beat',
                category: 'Matic',
                year: '2024',
                price: 80000,
                transmission: 'Automatic',
                cc: '110cc',
                available: true,
                desc: 'Irit, ringan, dan super lincah buat selap-selip di jalanan kota.',
                image: 'https://images.unsplash.com/photo-1622185135505-2d795003994a?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 2,
                name: 'Honda Vario 160',
                category: 'Matic',
                year: '2024',
                price: 115000,
                transmission: 'Automatic',
                cc: '160cc',
                available: true,
                desc: 'Bertenaga responsif, desain sporty, cocok untuk harian maupun touring ringan.',
                image: 'https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 3,
                name: 'Yamaha NMAX',
                category: 'Maxi',
                year: '2024',
                price: 140000,
                transmission: 'Automatic',
                cc: '155cc',
                available: true,
                desc: 'Posisi duduk santai, jok empuk, favorit utama untuk perjalanan jauh & berboncengan.',
                image: 'https://images.unsplash.com/photo-1558981852-426c6c22a060?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 4,
                name: 'Yamaha Aerox',
                category: 'Maxi',
                year: '2023',
                price: 135000,
                transmission: 'Automatic',
                cc: '155cc',
                available: true,
                desc: 'Tampilan agresif bergaya sporty dengan tarikan mesin VVA yang mantap.',
                image: 'https://images.unsplash.com/photo-1558981403-c5f9899a28bc?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 5,
                name: 'Honda PCX 160',
                category: 'Maxi',
                year: '2024',
                price: 145000,
                transmission: 'Automatic',
                cc: '160cc',
                available: false,
                desc: 'Elegan, suspensi halus, dan bagasi ekstra luas untuk bawaan perjalanan.',
                image: 'https://images.unsplash.com/photo-1558980664-769d59546b3d?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 6,
                name: 'Kawasaki KLX 150',
                category: 'Trail/Sport',
                year: '2023',
                price: 170000,
                transmission: 'Manual',
                cc: '150cc',
                available: true,
                desc: 'Siap melibas tanjakan dan jalur berbatu untuk petualangan alam & pegunungan.',
                image: 'https://images.unsplash.com/photo-1591637333184-19aa84b3e01f?auto=format&fit=crop&w=800&q=80'
            },
            {
                id: 7,
                name: 'Honda CBR150R',
                category: 'Trail/Sport',
                year: '2023',
                price: 185000,
                transmission: 'Manual',
                cc: '150cc',
                available: true,
                desc: 'Full fairing sporty dengan handling tajam dan performa stabil di kecepatan tinggi.',
                image: 'https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=800&q=80'
            }
        ];

        // App State
        let currentCategory = 'Semua';
        let currentSearch = '';
        let defaultDuration = 1;
        let selectedBike = null;

        const formatRupiah = (num) => 'Rp ' + num.toLocaleString('id-ID');

        // Render Catalog Grid
        function renderCatalog() {
            const grid = document.getElementById('catalog-grid');
            const emptyState = document.getElementById('empty-state');

            const filtered = motorcycles.filter(bike => {
                const matchCat = currentCategory === 'Semua' || bike.category === currentCategory;
                const q = currentSearch.toLowerCase().trim();
                const matchSearch = !q || bike.name.toLowerCase().includes(q) || bike.category.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.classList.add('hidden');
                emptyState.classList.remove('hidden');
                return;
            }

            grid.classList.remove('hidden');
            emptyState.classList.add('hidden');

            grid.innerHTML = filtered.map(bike => `
                <article class="motor-card bg-white rounded-2xl border border-slate-200 overflow-hidden flex flex-col">
                    <!-- Image & Status Badge -->
                    <div class="relative aspect-[16/10] bg-slate-200 overflow-hidden">
                        <img src="${bike.image}" alt="${bike.name}"
                             onerror="this.onerror=null;this.src='https://placehold.co/800x500/0f172a/f97316?text=${encodeURIComponent(bike.name)}';"
                             class="w-full h-full object-cover ${bike.available ? '' : 'grayscale opacity-75'}">
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-lg bg-slateDark/85 backdrop-blur-sm text-white text-[11px] font-bold">
                            ${bike.category}
                        </span>
                        <span class="absolute top-3 right-3 px-2.5 py-1 rounded-lg text-[11px] font-bold flex items-center gap-1.5 ${bike.available ? 'bg-emerald-500 text-white' : 'bg-slate-800 text-slate-300'}">
                            <span class="w-1.5 h-1.5 rounded-full ${bike.available ? 'bg-white' : 'bg-slate-400'}"></span>
                            ${bike.available ? 'Tersedia' : 'Disewa'}
                        </span>
                    </div>

                    <!-- Card Details -->
                    <div class="p-5 flex-1 flex flex-col">
                        <div class="flex items-start justify-between gap-2 mb-1.5">
                            <h3 class="font-display font-extrabold text-lg text-slateDark">${bike.name}</h3>
                            <span class="text-xs font-bold text-slate-500 bg-slate-100 px-2 py-0.5 rounded-md">${bike.year}</span>
                        </div>

                        <p class="text-xs text-slate-500 leading-relaxed mb-4">${bike.desc}</p>

                        <!-- Mini Specs -->
                        <div class="flex items-center gap-3 text-xs font-semibold text-slate-600 mb-5">
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100">${bike.cc}</span>
                            <span class="px-2.5 py-1 rounded-lg bg-slate-100">${bike.transmission}</span>
                        </div>

                        <!-- Price & CTA -->
                        <div class="mt-auto pt-4 border-t border-slate-100 flex items-center justify-between gap-3">
                            <div>
                                <span class="block text-[11px] font-semibold text-slate-400">Mulai dari</span>
                                <span class="font-display font-extrabold text-lg text-brand-orange">${formatRupiah(bike.price)}</span>
                                <span class="text-xs text-slate-500 font-medium">/hari</span>
                            </div>

                            ${bike.available
                                ? `<button onclick="openBookingModal(${bike.id})" class="px-4 py-2.5 rounded-xl bg-slateDark hover:bg-brand-orange text-white text-xs font-bold transition-colors shadow-sm">
                                        Sewa Motor Ini
                                   </button>`
                                : `<button disabled class="px-4 py-2.5 rounded-xl bg-slate-200 text-slate-500 text-xs font-bold cursor-not-allowed">
                                        Penuh
                                   </button>`
                            }
                        </div>
                    </div>
                </article>
            `).join('');
        }

        // Update Category Tab Styling
        function updateTabStyles() {
            document.querySelectorAll('.cat-tab').forEach(btn => {
                const isActive = btn.dataset.category === currentCategory;
                btn.className = isActive
                    ? 'cat-tab active px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-slateDark text-white shadow-md'
                    : 'cat-tab px-5 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all bg-white text-slate-600 border border-slate-200 hover:border-brand-orange hover:text-brand-orange';
            });
        }

        function resetCatalogFilters() {
            currentCategory = 'Semua';
            currentSearch = '';
            document.getElementById('catalog-search').value = '';
            document.getElementById('hero-keyword').value = '';
            document.getElementById('hero-category').value = 'Semua';
            updateTabStyles();
            renderCatalog();
        }

        // Booking Modal Logic
        function openBookingModal(bikeId) {
            selectedBike = motorcycles.find(b => b.id === bikeId);
            if (!selectedBike) return;

            document.getElementById('modal-bike-name').textContent = `${selectedBike.name} (${selectedBike.year})`;
            document.getElementById('book-price-info').value = `${formatRupiah(selectedBike.price)} / hari`;
            document.getElementById('book-days').value = defaultDuration;

            const today = new Date().toISOString().split('T')[0];
            const dateInput = document.getElementById('book-date');
            if (!dateInput.value) dateInput.value = today;
            dateInput.min = today;

            // Reset add-ons
            document.getElementById('addon-helmet').checked = false;
            document.getElementById('addon-raincoat').checked = false;
            document.getElementById('addon-delivery').checked = false;

            calculateTotal();

            const modal = document.getElementById('booking-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeBookingModal() {
            const modal = document.getElementById('booking-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        function calculateTotal() {
            if (!selectedBike) return;

            const days = Math.max(1, parseInt(document.getElementById('book-days').value, 10) || 1);
            const baseCost = selectedBike.price * days;

            const helmetCost = document.getElementById('addon-helmet').checked ? 15000 : 0;
            const raincoatCost = document.getElementById('addon-raincoat').checked ? 10000 : 0;
            const deliveryCost = document.getElementById('addon-delivery').checked ? 25000 : 0;
            const addonCost = helmetCost + raincoatCost + deliveryCost;

            const grandTotal = baseCost + addonCost;

            document.getElementById('calc-base-label').textContent = `Sewa ${selectedBike.name} (${days} hari)`;
            document.getElementById('calc-base-val').textContent = formatRupiah(baseCost);
            document.getElementById('calc-addon-val').textContent = formatRupiah(addonCost);
            document.getElementById('calc-total-val').textContent = formatRupiah(grandTotal);
        }

        // Initialize Events
        document.addEventListener('DOMContentLoaded', () => {
            renderCatalog();

            // Mobile menu toggle
            const mobileBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const iconOpen = document.getElementById('menu-icon-open');
            const iconClose = document.getElementById('menu-icon-close');

            mobileBtn.addEventListener('click', () => {
                const isHidden = mobileMenu.classList.toggle('hidden');
                iconOpen.classList.toggle('hidden', !isHidden);
                iconClose.classList.toggle('hidden', isHidden);
            });

            document.querySelectorAll('.mobile-link').forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                    iconOpen.classList.remove('hidden');
                    iconClose.classList.add('hidden');
                });
            });

            // Hero Quick Search Form
            document.getElementById('hero-search-form').addEventListener('submit', (e) => {
                e.preventDefault();
                currentSearch = document.getElementById('hero-keyword').value;
                currentCategory = document.getElementById('hero-category').value;
                defaultDuration = Math.max(1, parseInt(document.getElementById('hero-days').value, 10) || 1);

                document.getElementById('catalog-search').value = currentSearch;
                updateTabStyles();
                renderCatalog();
                document.getElementById('katalog').scrollIntoView({ behavior: 'smooth' });
            });

            // Category Tabs
            document.querySelectorAll('.cat-tab').forEach(btn => {
                btn.addEventListener('click', () => {
                    currentCategory = btn.dataset.category;
                    updateTabStyles();
                    renderCatalog();
                });
            });

            // Real-time Catalog Search
            document.getElementById('catalog-search').addEventListener('input', (e) => {
                currentSearch = e.target.value;
                renderCatalog();
            });

            // Modal dynamic calculation listeners
            document.getElementById('book-days').addEventListener('input', calculateTotal);
            document.getElementById('addon-helmet').addEventListener('change', calculateTotal);
            document.getElementById('addon-raincoat').addEventListener('change', calculateTotal);
            document.getElementById('addon-delivery').addEventListener('change', calculateTotal);

            // Close modal on backdrop click
            document.getElementById('booking-modal').addEventListener('click', (e) => {
                if (e.target.id === 'booking-modal') closeBookingModal();
            });

            // Submit Booking to WhatsApp
            document.getElementById('booking-form').addEventListener('submit', (e) => {
                e.preventDefault();
                if (!selectedBike) return;

                const name = document.getElementById('book-name').value.trim();
                const date = document.getElementById('book-date').value;
                const days = document.getElementById('book-days').value;
                const total = document.getElementById('calc-total-val').textContent;

                const addons = [];
                if (document.getElementById('addon-helmet').checked) addons.push('Helm Ekstra');
                if (document.getElementById('addon-raincoat').checked) addons.push('Jas Hujan Ekstra');
                if (document.getElementById('addon-delivery').checked) addons.push('Antar-Jemput Unit');
                const addonText = addons.length > 0 ? addons.join(', ') : 'Tidak ada';

                const message =
                    `Halo GasPol MotoRent! Saya ingin booking motor:%0A%0A` +
                    `*Nama:* ${name}%0A` +
                    `*Unit:* ${selectedBike.name} (${selectedBike.year})%0A` +
                    `*Tanggal Mulai:* ${date}%0A` +
                    `*Durasi:* ${days} hari%0A` +
                    `*Add-On:* ${addonText}%0A` +
                    `*Total Estimasi:* ${total}%0A%0A` +
                    `Mohon konfirmasi ketersediaan unitnya ya. Terima kasih!`;

                window.open(`https://wa.me/6281234567890?text=${message}`, '_blank');
                closeBookingModal();
            });
        });
    </script>
</body>
</html>
