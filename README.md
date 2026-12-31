```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wilson Tony | Dependable Driver & Fieldwork Specialist</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        sand: {
                            50: '#FAF8F5',
                            100: '#F3EFE9',
                            200: '#E5DDD0',
                            300: '#D2C5B1',
                        },
                        sage: {
                            50: '#F2F5F2',
                            100: '#E1E7E0',
                            500: '#5C7258',
                            600: '#495C46',
                            700: '#3B4B39',
                        },
                        charcoal: {
                            800: '#2A2C2B',
                            900: '#1D1F1E',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Subtle custom transitions and lightbox animation */
        .lightbox-enter {
            animation: fadeIn 0.2s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.97); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body class="bg-sand-50 text-charcoal-900 font-sans antialiased selection:bg-sage-500 selection:text-white">

    <!-- Sticky Navigation Bar -->
    <header class="sticky top-0 z-40 w-full bg-sand-50/90 backdrop-blur-md border-b border-sand-200 transition-all">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Brand / Logo -->
                <a href="#top" class="flex items-center gap-2.5 group">
                    <div class="w-9 h-9 rounded-full bg-sage-600 text-white flex items-center justify-center font-display font-bold text-sm shadow-sm group-hover:bg-sage-700 transition-colors">
                        WT
                    </div>
                    <span class="font-display font-bold text-lg sm:text-xl tracking-tight text-charcoal-900">
                        Wilson Tony
                    </span>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-charcoal-800">
                    <a href="#about" class="hover:text-sage-600 transition-colors">About</a>
                    <a href="#services" class="hover:text-sage-600 transition-colors">Services</a>
                    <a href="#gallery" class="hover:text-sage-600 transition-colors">Gallery</a>
                    <a href="#contact" class="px-4 py-2 rounded-full bg-charcoal-900 text-sand-50 hover:bg-sage-600 transition-colors shadow-sm">
                        Contact Me
                    </a>
                </nav>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" type="button" aria-label="Toggle Menu" class="md:hidden p-2 rounded-lg text-charcoal-800 hover:bg-sand-200/70 transition-colors">
                    <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                    <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Mobile Dropdown Menu -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-sand-200 bg-sand-50">
            <div class="px-4 pt-2 pb-4 space-y-1">
                <a href="#about" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-charcoal-800 hover:bg-sand-100 hover:text-sage-600">About</a>
                <a href="#services" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-charcoal-800 hover:bg-sand-100 hover:text-sage-600">Services</a>
                <a href="#gallery" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-charcoal-800 hover:bg-sand-100 hover:text-sage-600">Gallery</a>
                <a href="#contact" class="mobile-nav-link block mt-2 px-3 py-2.5 rounded-lg text-base font-medium text-center bg-sage-600 text-white hover:bg-sage-700">Contact Me</a>
            </div>
        </div>
    </header>

    <main id="top">
        <!-- Hero Section -->
        <section class="relative overflow-hidden py-14 sm:py-20 lg:py-28">
            <!-- Subtle decorative background circle -->
            <div class="absolute -top-24 -right-24 w-96 h-96 bg-sage-100/70 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-80 h-80 bg-sand-200/60 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
                    <!-- Text Content -->
                    <div class="lg:col-span-7 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-sage-100 text-sage-700 text-xs sm:text-sm font-medium mb-6">
                            <span class="w-2 h-2 rounded-full bg-sage-500 animate-pulse"></span>
                            Available in Nairobi, Kenya
                        </div>
                        <h1 class="font-display font-extrabold text-4xl sm:text-5xl lg:text-6xl tracking-tight text-charcoal-900 leading-[1.12]">
                            Wilson Tony
                        </h1>
                        <p class="mt-4 text-lg sm:text-xl font-medium text-sage-700">
                            Dependable Driver &amp; Fieldwork Specialist in Nairobi
                        </p>
                        <p class="mt-4 text-base sm:text-lg text-charcoal-800/80 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                            Calm, adaptable, and committed to getting the job done safely and on time.
                        </p>

                        <!-- CTA Buttons -->
                        <div class="mt-8 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                            <a href="#contact" class="w-full sm:w-auto px-7 py-3.5 rounded-full bg-charcoal-900 text-sand-50 font-semibold text-sm sm:text-base shadow-md hover:bg-sage-600 transition-all hover:-translate-y-0.5 text-center">
                                Contact Me
                            </a>
                            <a href="#gallery" class="w-full sm:w-auto px-7 py-3.5 rounded-full bg-white text-charcoal-900 font-semibold text-sm sm:text-base border border-sand-300 shadow-sm hover:border-sage-500 hover:text-sage-700 transition-all hover:-translate-y-0.5 text-center">
                                View Gallery
                            </a>
                        </div>
                    </div>

                    <!-- Portrait Image Slot -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="relative w-full max-w-sm">
                            <!-- Offset decorative frame -->
                            <div class="absolute inset-0 translate-x-3 translate-y-3 rounded-3xl bg-sage-500/20 -z-10"></div>
                            <div class="relative aspect-[3/4] w-full rounded-3xl overflow-hidden bg-sand-200 border-4 border-white shadow-xl">
                                <img
                                    id="hero-portrait"
                                    src="e4696ff0-7451-45c8-8031-2b0d1e76362e-1_all_105.jpg"
                                    alt="Portrait of Wilson Tony"
                                    class="w-full h-full object-cover object-center transition-transform duration-500 hover:scale-105"
                                    onerror="this.onerror=null; this.src='https://placehold.co/600x800/495C46/FAF8F5?text=Wilson+Tony%0APortrait';"
                                >
                                <!-- Subtle bottom gradient label -->
                                <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-charcoal-900/75 via-charcoal-900/25 to-transparent p-5">
                                    <p class="text-white font-display font-semibold text-sm">Wilson Tony</p>
                                    <p class="text-sand-100/90 text-xs">Nairobi, Kenya</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-16 sm:py-24 bg-white border-y border-sand-200/80">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="max-w-3xl mx-auto text-center mb-12 sm:mb-16">
                    <p class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-sage-600 mb-2">Get to Know Me</p>
                    <h2 class="font-display font-bold text-3xl sm:text-4xl text-charcoal-900">About Wilson Tony</h2>
                    <p class="mt-5 text-base sm:text-lg text-charcoal-800/85 leading-relaxed">
                        Wilson Tony is a Nairobi-based driver known for his reliability, calm demeanor, and flexibility in fieldwork. Born on November 2, 1999, he adapts easily to changing schedules and environments, bringing professionalism and dedication to both daily driving duties and on-the-ground assignments.
                    </p>
                </div>

                <!-- Quick Profile Facts Card Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                    <!-- Fact 1 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Full Name</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">Wilson Tony</p>
                    </div>
                    <!-- Fact 2 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Date of Birth</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">November 2, 1999</p>
                    </div>
                    <!-- Fact 3 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Age</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">27 Years</p>
                    </div>
                    <!-- Fact 4 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Location</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">Nairobi, Kenya</p>
                    </div>
                    <!-- Fact 5 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Occupation</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">Driver &amp; Fieldwork</p>
                    </div>
                    <!-- Fact 6 -->
                    <div class="p-6 rounded-2xl bg-sand-50 border border-sand-200 hover:border-sage-500/40 transition-colors">
                        <p class="text-xs font-semibold uppercase tracking-wider text-sage-600 mb-1">Status</p>
                        <p class="text-lg font-display font-bold text-charcoal-900">Single</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Services / Capabilities Section -->
        <section id="services" class="py-16 sm:py-24 bg-sand-50">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-12 sm:mb-16">
                    <p class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-sage-600 mb-2">What I Bring</p>
                    <h2 class="font-display font-bold text-3xl sm:text-4xl text-charcoal-900">Services &amp; Capabilities</h2>
                    <p class="mt-3 text-base text-charcoal-800/80">
                        Focused on safe transport, dependable coordination, and smooth execution in both city and field settings.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <!-- Service 1 -->
                    <div class="p-6 rounded-2xl bg-white border border-sand-200 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M9 17a2 2 0 11-4 0 2 2 0 014 0zM19 17a2 2 0 11-4 0 2 2 0 014 0z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M13 16V6a1 1 0 00-1-1H4a1 1 0 00-1 1v10a1 1 0 001 1h1m8-1a1 1 0 01-1 1H9m4-1V8a1 1 0 011-1h2.586a1 1 0 01.707.293l3.414 3.414a1 1 0 01.293.707V16a1 1 0 01-1 1h-1m-6-1a1 1 0 001 1h1M5 17a2 2 0 104 0m-4 0a2 2 0 114 0m6 0a2 2 0 104 0m-4 0a2 2 0 114 0"></path>
                            </svg>
                        </div>
                        <h3 class="font-display font-bold text-lg text-charcoal-900 mb-2">Reliable City &amp; Regional Driving</h3>
                        <p class="text-sm text-charcoal-800/80 leading-relaxed">
                            Well-versed in Nairobi routes and regional travel, prioritizing passenger safety, vehicle care, and timely arrivals.
                        </p>
                    </div>

                    <!-- Service 2 -->
                    <div class="p-6 rounded-2xl bg-white border border-sand-200 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                            </svg>
                        </div>
                        <h3 class="font-display font-bold text-lg text-charcoal-900 mb-2">Flexible Fieldwork Support</h3>
                        <p class="text-sm text-charcoal-800/80 leading-relaxed">
                            Ready to assist on-the-ground operations, site visits, logistics, and dynamic assignments across varying environments.
                        </p>
                    </div>

                    <!-- Service 3 -->
                    <div class="p-6 rounded-2xl bg-white border border-sand-200 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <h3 class="font-display font-bold text-lg text-charcoal-900 mb-2">Schedule Adaptability</h3>
                        <p class="text-sm text-charcoal-800/80 leading-relaxed">
                            Easily adjusts to early departures, extended shifts, and last-minute route changes without compromising professionalism.
                        </p>
                    </div>

                    <!-- Service 4 -->
                    <div class="p-6 rounded-2xl bg-white border border-sand-200 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all">
                        <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
                            </svg>
                        </div>
                        <h3 class="font-display font-bold text-lg text-charcoal-900 mb-2">Calm Under Pressure</h3>
                        <p class="text-sm text-charcoal-800/80 leading-relaxed">
                            Maintains a composed, respectful demeanor in heavy traffic, tight timelines, and demanding fieldwork conditions.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Photo Gallery Section -->
        <section id="gallery" class="py-16 sm:py-24 bg-white border-y border-sand-200/80">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 sm:mb-12 gap-4">
                    <div>
                        <p class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-sage-600 mb-2">Gallery</p>
                        <h2 class="font-display font-bold text-3xl sm:text-4xl text-charcoal-900">Photo Gallery</h2>
                        <p class="mt-2 text-sm sm:text-base text-charcoal-800/75">
                            Click any photo to view it full-size. You can also preview your own local image files right here.
                        </p>
                    </div>
                </div>

                <!-- 4-Photo Responsive Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <!-- Photo Card 1 -->
                    <figure class="group flex flex-col rounded-2xl overflow-hidden bg-sand-50 border border-sand-200 shadow-sm hover:shadow-lg transition-all">
                        <div class="relative aspect-[3/4] overflow-hidden bg-sand-200 cursor-pointer" onclick="openLightbox('gallery-img-1', 'Casual Style - Nairobi')">
                            <img
                                id="gallery-img-1"
                                src="e4696ff0-7451-45c8-8031-2b0d1e76362e-1_all_186.jpg"
                                alt="Casual Style - Nairobi"
                                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                                onerror="this.onerror=null; this.src='https://placehold.co/600x800/E5DDD0/2A2C2B?text=Casual+Style%0ANairobi';"
                            >
                            <div class="absolute inset-0 bg-charcoal-900/0 group-hover:bg-charcoal-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 transition-opacity px-3 py-1.5 rounded-full bg-white/90 text-charcoal-900 text-xs font-semibold shadow-sm">
                                    View Full Size
                                </span>
                            </div>
                        </div>
                        <figcaption class="p-4 flex items-center justify-between gap-2">
                            <span class="text-sm font-medium text-charcoal-900">Casual Style - Nairobi</span>
                            <label class="cursor-pointer text-xs font-medium text-sage-600 hover:text-sage-700 bg-sage-100 hover:bg-sage-200/70 px-2.5 py-1 rounded-md transition-colors shrink-0" title="Preview local image file">
                                Replace
                                <input type="file" accept="image/*" class="hidden" onchange="previewLocalImage(event, 'gallery-img-1')">
                            </label>
                        </figcaption>
                    </figure>

                    <!-- Photo Card 2 -->
                    <figure class="group flex flex-col rounded-2xl overflow-hidden bg-sand-50 border border-sand-200 shadow-sm hover:shadow-lg transition-all">
                        <div class="relative aspect-[3/4] overflow-hidden bg-sand-200 cursor-pointer" onclick="openLightbox('gallery-img-2', 'Portrait - Floral Shirt & Wrap')">
                            <img
                                id="gallery-img-2"
                                src="e4696ff0-7451-45c8-8031-2b0d1e76362e-1_all_105.jpg"
                                alt="Portrait - Floral Shirt & Wrap"
                                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                                onerror="this.onerror=null; this.src='https://placehold.co/600x800/495C46/FAF8F5?text=Portrait%0AFloral+Shirt+%26+Wrap';"
                            >
                            <div class="absolute inset-0 bg-charcoal-900/0 group-hover:bg-charcoal-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 transition-opacity px-3 py-1.5 rounded-full bg-white/90 text-charcoal-900 text-xs font-semibold shadow-sm">
                                    View Full Size
                                </span>
                            </div>
                        </div>
                        <figcaption class="p-4 flex items-center justify-between gap-2">
                            <span class="text-sm font-medium text-charcoal-900">Portrait - Floral Shirt &amp; Wrap</span>
                            <label class="cursor-pointer text-xs font-medium text-sage-600 hover:text-sage-700 bg-sage-100 hover:bg-sage-200/70 px-2.5 py-1 rounded-md transition-colors shrink-0" title="Preview local image file">
                                Replace
                                <input type="file" accept="image/*" class="hidden" onchange="previewLocalImage(event, 'gallery-img-2', true)">
                            </label>
                        </figcaption>
                    </figure>

                    <!-- Photo Card 3 -->
                    <figure class="group flex flex-col rounded-2xl overflow-hidden bg-sand-50 border border-sand-200 shadow-sm hover:shadow-lg transition-all">
                        <div class="relative aspect-[3/4] overflow-hidden bg-sand-200 cursor-pointer" onclick="openLightbox('gallery-img-3', 'Traditional Attire - Kanzu & Kofia')">
                            <img
                                id="gallery-img-3"
                                src="e4696ff0-7451-45c8-8031-2b0d1e76362e-1_all_403.jpg"
                                alt="Traditional Attire - Kanzu & Kofia"
                                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                                onerror="this.onerror=null; this.src='https://placehold.co/600x800/D2C5B1/1D1F1E?text=Traditional+Attire%0AKanzu+%26+Kofia';"
                            >
                            <div class="absolute inset-0 bg-charcoal-900/0 group-hover:bg-charcoal-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 transition-opacity px-3 py-1.5 rounded-full bg-white/90 text-charcoal-900 text-xs font-semibold shadow-sm">
                                    View Full Size
                                </span>
                            </div>
                        </div>
                        <figcaption class="p-4 flex items-center justify-between gap-2">
                            <span class="text-sm font-medium text-charcoal-900">Traditional Attire - Kanzu &amp; Kofia</span>
                            <label class="cursor-pointer text-xs font-medium text-sage-600 hover:text-sage-700 bg-sage-100 hover:bg-sage-200/70 px-2.5 py-1 rounded-md transition-colors shrink-0" title="Preview local image file">
                                Replace
                                <input type="file" accept="image/*" class="hidden" onchange="previewLocalImage(event, 'gallery-img-3')">
                            </label>
                        </figcaption>
                    </figure>

                    <!-- Photo Card 4 -->
                    <figure class="group flex flex-col rounded-2xl overflow-hidden bg-sand-50 border border-sand-200 shadow-sm hover:shadow-lg transition-all">
                        <div class="relative aspect-[3/4] overflow-hidden bg-sand-200 cursor-pointer" onclick="openLightbox('gallery-img-4', 'Looking Ahead')">
                            <img
                                id="gallery-img-4"
                                src="e4696ff0-7451-45c8-8031-2b0d1e76362e-1_all_369.jpg"
                                alt="Looking Ahead"
                                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                                onerror="this.onerror=null; this.src='https://placehold.co/600x800/3B4B39/FAF8F5?text=Looking+Ahead';"
                            >
                            <div class="absolute inset-0 bg-charcoal-900/0 group-hover:bg-charcoal-900/20 transition-colors flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 transition-opacity px-3 py-1.5 rounded-full bg-white/90 text-charcoal-900 text-xs font-semibold shadow-sm">
                                    View Full Size
                                </span>
                            </div>
                        </div>
                        <figcaption class="p-4 flex items-center justify-between gap-2">
                            <span class="text-sm font-medium text-charcoal-900">Looking Ahead</span>
                            <label class="cursor-pointer text-xs font-medium text-sage-600 hover:text-sage-700 bg-sage-100 hover:bg-sage-200/70 px-2.5 py-1 rounded-md transition-colors shrink-0" title="Preview local image file">
                                Replace
                                <input type="file" accept="image/*" class="hidden" onchange="previewLocalImage(event, 'gallery-img-4')">
                            </label>
                        </figcaption>
                    </figure>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-16 sm:py-24 bg-sand-50">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                    <!-- Contact Information -->
                    <div class="lg:col-span-5">
                        <p class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-sage-600 mb-2">Get in Touch</p>
                        <h2 class="font-display font-bold text-3xl sm:text-4xl text-charcoal-900">Let's Work Together</h2>
                        <p class="mt-4 text-base text-charcoal-800/80 leading-relaxed">
                            Need a reliable driver or flexible fieldwork support in Nairobi and beyond? Reach out directly by phone, email, or the inquiry form.
                        </p>

                        <div class="mt-8 space-y-5">
                            <!-- Phone -->
                            <a href="tel:0711160055" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-sand-200 hover:border-sage-500 transition-colors group">
                                <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 group-hover:bg-sage-600 group-hover:text-white transition-colors">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                                    </svg>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold uppercase tracking-wider text-charcoal-800/60">Phone</p>
                                    <p class="text-base font-display font-bold text-charcoal-900">0711160055</p>
                                </div>
                            </a>

                            <!-- Email -->
                            <a href="mailto:kingcapu7@gmail.com" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-sand-200 hover:border-sage-500 transition-colors group">
                                <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0 group-hover:bg-sage-600 group-hover:text-white transition-colors">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                                    </svg>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold uppercase tracking-wider text-charcoal-800/60">Email</p>
                                    <p class="text-base font-display font-bold text-charcoal-900 break-all">kingcapu7@gmail.com</p>
                                </div>
                            </a>

                            <!-- Location -->
                            <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-sand-200">
                                <div class="w-12 h-12 rounded-xl bg-sage-100 text-sage-700 flex items-center justify-center shrink-0">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                                    </svg>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold uppercase tracking-wider text-charcoal-800/60">Location</p>
                                    <p class="text-base font-display font-bold text-charcoal-900">Nairobi, Kenya</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Contact Inquiry Form -->
                    <div class="lg:col-span-7">
                        <div class="p-6 sm:p-8 rounded-3xl bg-white border border-sand-200 shadow-sm">
                            <h3 class="font-display font-bold text-xl text-charcoal-900 mb-6">Send an Inquiry</h3>
                            <form id="contact-form" class="space-y-5">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                    <div>
                                        <label for="sender-name" class="block text-sm font-medium text-charcoal-800 mb-1.5">Your Name</label>
                                        <input type="text" id="sender-name" required placeholder="Jane Doe" class="w-full px-4 py-3 rounded-xl bg-sand-50 border border-sand-200 text-charcoal-900 placeholder:text-charcoal-800/40 focus:outline-none focus:ring-2 focus:ring-sage-500 focus:border-transparent transition-all">
                                    </div>
                                    <div>
                                        <label for="sender-phone" class="block text-sm font-medium text-charcoal-800 mb-1.5">Phone or Email</label>
                                        <input type="text" id="sender-phone" required placeholder="07XX XXX XXX" class="w-full px-4 py-3 rounded-xl bg-sand-50 border border-sand-200 text-charcoal-900 placeholder:text-charcoal-800/40 focus:outline-none focus:ring-2 focus:ring-sage-500 focus:border-transparent transition-all">
                                    </div>
                                </div>
                                <div>
                                    <label for="sender-subject" class="block text-sm font-medium text-charcoal-800 mb-1.5">Subject</label>
                                    <input type="text" id="sender-subject" required placeholder="Driving assignment / Fieldwork support" class="w-full px-4 py-3 rounded-xl bg-sand-50 border border-sand-200 text-charcoal-900 placeholder:text-charcoal-800/40 focus:outline-none focus:ring-2 focus:ring-sage-500 focus:border-transparent transition-all">
                                </div>
                                <div>
                                    <label for="sender-message" class="block text-sm font-medium text-charcoal-800 mb-1.5">Message</label>
                                    <textarea id="sender-message" rows="4" required placeholder="Share details about the schedule, location, or assignment..." class="w-full px-4 py-3 rounded-xl bg-sand-50 border border-sand-200 text-charcoal-900 placeholder:text-charcoal-800/40 focus:outline-none focus:ring-2 focus:ring-sage-500 focus:border-transparent transition-all resize-none"></textarea>
                                </div>

                                <button type="submit" class="w-full py-3.5 px-6 rounded-xl bg-sage-600 hover:bg-sage-700 text-white font-semibold text-base shadow-sm transition-all cursor-pointer">
                                    Send Message
                                </button>
                            </form>

                            <!-- Confirmation Message Box (No alert()) -->
                            <div id="form-feedback" class="hidden mt-5 p-4 rounded-xl bg-sage-50 border border-sage-500/30 text-sage-700 text-sm font-medium">
                                Thank you for reaching out! Your message has been prepared. You can also call <a href="tel:0711160055" class="underline font-bold">0711160055</a> or email <a href="mailto:kingcapu7@gmail.com" class="underline font-bold">kingcapu7@gmail.com</a> directly for a quick response.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-charcoal-900 text-sand-200 py-8 border-t border-charcoal-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm">
            <p>&copy; <span id="current-year"></span> Wilson Tony. All rights reserved.</p>
            <p class="text-sand-300/80">Dependable Driver &amp; Fieldwork Specialist &middot; Nairobi, Kenya</p>
        </div>
    </footer>

    <!-- Interactive Lightbox Modal -->
    <div id="lightbox-modal" class="hidden fixed inset-0 z-50 bg-charcoal-900/90 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeLightbox(event)">
        <div class="relative max-w-3xl w-full lightbox-enter" onclick="event.stopPropagation()">
            <button
                type="button"
                onclick="closeLightbox()"
                aria-label="Close lightbox"
                class="absolute -top-12 right-0 text-white/80 hover:text-white p-2 rounded-full transition-colors flex items-center gap-1 text-sm font-medium"
            >
                <span>Close</span>
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                </svg>
            </button>
            <div class="bg-charcoal-900 rounded-2xl overflow-hidden shadow-2xl border border-white/10">
                <img id="lightbox-img" src="" alt="" class="w-full max-h-[80vh] object-contain bg-black/40">
                <div class="px-5 py-3.5 bg-charcoal-800 text-sand-50 text-center">
                    <p id="lightbox-caption" class="font-display font-medium text-sm sm:text-base"></p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Set current copyright year dynamically
        document.getElementById('current-year').textContent = new Date().getFullYear();

        // Mobile navigation toggle logic
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const menuIconOpen = document.getElementById('menu-icon-open');
        const menuIconClose = document.getElementById('menu-icon-close');
        const mobileNavLinks = document.querySelectorAll('.mobile-nav-link');

        function toggleMobileMenu() {
            mobileMenu.classList.toggle('hidden');
            menuIconOpen.classList.toggle('hidden');
            menuIconClose.classList.toggle('hidden');
        }

        mobileMenuBtn.addEventListener('click', toggleMobileMenu);
        mobileNavLinks.forEach(link => {
            link.addEventListener('click', () => {
                if (!mobileMenu.classList.contains('hidden')) {
                    toggleMobileMenu();
                }
            });
        });

        // Lightbox Modal logic
        const lightboxModal = document.getElementById('lightbox-modal');
        const lightboxImg = document.getElementById('lightbox-img');
        const lightboxCaption = document.getElementById('lightbox-caption');

        function openLightbox(imgId, caption) {
            const sourceImg = document.getElementById(imgId);
            if (!sourceImg) return;
            lightboxImg.src = sourceImg.src;
            lightboxImg.alt = caption;
            lightboxCaption.textContent = caption;
            lightboxModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeLightbox() {
            lightboxModal.classList.add('hidden');
            document.body.style.overflow = '';
        }

        // Close lightbox with Escape key
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && !lightboxModal.classList.contains('hidden')) {
                closeLightbox();
            }
        });

        // Preview local image files right in the browser for each gallery card
        function previewLocalImage(event, targetImgId, syncHero = false) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const targetImg = document.getElementById(targetImgId);
                if (targetImg) {
                    targetImg.src = e.target.result;
                }
                if (syncHero) {
                    const heroPortrait = document.getElementById('hero-portrait');
                    if (heroPortrait) {
                        heroPortrait.src = e.target.result;
                    }
                }
            };
            reader.readAsDataURL(file);
        }

        // Contact inquiry form submission handler (displays friendly message box)
        const contactForm = document.getElementById('contact-form');
        const formFeedback = document.getElementById('form-feedback');

        contactForm.addEventListener('submit', function(e) {
            e.preventDefault();
            formFeedback.classList.remove('hidden');
            contactForm.reset();
        });
    </script>
</body>
</html>
```
