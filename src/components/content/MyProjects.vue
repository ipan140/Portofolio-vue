<script setup>
import { ref, computed } from 'vue';

const searchQuery = ref('');

// Helper untuk menyingkat teks badge tipe proyek di mobile agar tidak terpotong
const formatMobileType = (type) => {
    if (!type) return '';
    if (type.includes('Fullstack')) return 'Fullstack';
    if (type.includes('Backend')) return 'Backend';
    if (type.includes('Mobile')) return 'Mobile';
    if (type.includes('Web App') || type.includes('Web Application')) return 'Web App';
    if (type.includes('Website')) return 'Website';
    if (type.includes('UI/UX')) return 'UI/UX';
    if (type.includes('IoT')) return 'IoT';
    if (type.includes('AI')) return 'AI Tools';
    if (type.includes('Cloud')) return 'Cloud';
    if (type.includes('Game')) return 'Game Dev';
    return type;
};

// Data projects: Diangkat langsung dari seluruh repositori nyata GitHub @ipan140 (FE & BE terpadu)
const projects = ref([
    {
        name: 'UHS Urban Service',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-building',
        iconBg: 'bg-brand-pink/15 border-brand-pink/30 text-brand-pink',
        description: 'Platform layanan perkotaan (UHS Urban Service) dengan antarmuka web modern berbasis Vue.js dan Tailwind CSS, backend REST API menggunakan C# .NET, database PostgreSQL, serta dokumentasi API interaktif dengan Swagger.',
        tags: ['Tailwind CSS', 'Vue.js', 'C#', '.NET', 'PostgreSQL', 'Swagger']
    },
    {
        name: 'MPM Nest',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-objects-column',
        iconBg: 'bg-indigo-500/15 border-indigo-500/30 text-indigo-500',
        description: 'Sistem manajemen terintegrasi MPM Nest dengan frontend responsif Vue.js & Tailwind CSS, backend enterprise C# .NET, basis data PostgreSQL, dan dokumentasi endpoint Swagger.',
        tags: ['Tailwind CSS', 'Vue.js', 'C#', '.NET', 'PostgreSQL', 'Swagger']
    },
    {
        name: 'MPM LMS',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-graduation-cap',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        description: 'Learning Management System (LMS) untuk MPM yang dibangun dengan Vue.js dan Tailwind CSS di sisi frontend, backend C# .NET yang terstruktur, database PostgreSQL, serta integrasi Swagger API docs.',
        tags: ['Tailwind CSS', 'Vue.js', 'C#', '.NET', 'PostgreSQL', 'Swagger']
    },
    {
        name: 'Clipper Studio — AI Video Repurposing & Clipping Engine',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-video',
        iconBg: 'bg-brand-pink/15 border-brand-pink/30 text-brand-pink',
        githubUrl: 'https://github.com/ipan140/Fe-Vidio-cliper',
        description: 'Platform AI Video Repurposing yang mengubah video panjang menjadi klip vertikal (9:16, 4:5, 1:1) dengan multi-provider AI, FFmpeg, frontend TypeScript, dan backend Go (Echo, PostgreSQL, Redis, RabbitMQ).',
        tags: ['TypeScript', 'Go (Golang)', 'Echo v4', 'PostgreSQL', 'Redis', 'RabbitMQ', 'FFmpeg']
    },
    {
        name: 'Scraper Rust — Modular WebDriver Scraper Engine',
        type: 'Backend & Automation',
        typeColor: 'amber',
        icon: 'pi pi-bolt',
        iconBg: 'bg-orange-500/15 border-orange-500/30 text-orange-500',
        githubUrl: 'https://github.com/ipan140/Scraping-rust',
        description: 'Web scraper modular berbasis Rust dan WebDriver (thirtyfour) dengan konfigurasi YAML, isolasi error per kategori, screenshot otomatis, Docker, serta ekspor JSON, JSONL, dan CSV.',
        tags: ['Rust', 'WebDriver', 'thirtyfour', 'YAML', 'Docker', 'CLI']
    },
    {
        name: 'Testron Studio (Browser Tester) — Automated Browser & API Testing',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-globe',
        iconBg: 'bg-orange-500/15 border-orange-500/30 text-orange-500',
        githubUrl: 'https://github.com/ipan140/Fe-Browser-Tester',
        description: 'Platform Automated Browser & API Testing (Testron Studio) dengan frontend Astro + Tailwind CSS serta backend Rust + Axum, SQLx (PostgreSQL), Redis, dan thirtyfour (W3C WebDriver).',
        tags: ['Astro', 'Tailwind CSS', 'Rust', 'Axum', 'PostgreSQL', 'Redis', 'WebDriver']
    },
    {
        name: 'Media Server — Personal Cloud Storage & Media Engine',
        type: 'Backend',
        typeColor: 'amber',
        icon: 'pi pi-cloud-upload',
        iconBg: 'bg-orange-500/15 border-orange-500/30 text-orange-500',
        githubUrl: 'https://github.com/ipan140/media-server',
        description: 'Personal cloud storage & media management backend berbasis Rust (Axum), PostgreSQL (SQLx), WebSocket, OpenAPI, chunked upload, PDF merge/split, dan integrasi Midtrans.',
        tags: ['Rust', 'Axum', 'PostgreSQL', 'SQLx', 'WebSocket', 'Midtrans']
    },
    {
        name: 'Omnichannel Sync — Multi-Marketplace Engine',
        type: 'Backend',
        typeColor: 'blue',
        icon: 'pi pi-sync',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/BE-omnichannel-sync',
        description: 'Backend API sinkronisasi stok, harga, dan pesanan multi-marketplace (Shopee, TikTok Shop, Lazada) menggunakan Bun, Elysia, Prisma 7, PostgreSQL, serta enkripsi AES-256-GCM.',
        tags: ['Bun', 'Elysia', 'TypeScript', 'Prisma 7', 'PostgreSQL', 'OpenAPI']
    },
    {
        name: 'Finance Tracker API — Modular Monolith',
        type: 'Backend',
        typeColor: 'green',
        icon: 'pi pi-wallet',
        iconBg: 'bg-emerald-500/15 border-emerald-500/30 text-emerald-500',
        githubUrl: 'https://github.com/ipan140/BE-finance-tracker',
        description: 'Backend Modular Monolith Clean Layered (N-Tier) untuk manajemen keuangan, anggaran, portofolio aset, & webhook mutasi menggunakan Bun, Elysia, Prisma, dan PostgreSQL.',
        tags: ['Bun', 'Elysia', 'TypeScript', 'Prisma', 'PostgreSQL', 'Cron']
    },
    {
        name: 'ArtCraft Suite — AI Skills & CLI Hub (NPM)',
        type: 'Developer Tools & AI',
        typeColor: 'purple',
        icon: 'pi pi-box',
        iconBg: 'bg-purple-500/15 border-purple-500/30 text-purple-500',
        githubUrl: 'https://github.com/ipan140/Artcraft-skill',
        description: 'Suite perkakas AI skills & CLI developer hub (npx artcraft-skill) berbasis TypeScript dan Node.js untuk otomasi workflow, design scaffolding, dan manajemen skill arsitektural.',
        tags: ['TypeScript', 'NPM Package', 'CLI Tool', 'AI Skills', 'Node.js']
    },
    {
        name: 'UltraFast Link Shortener & Telemetry Engine',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-link',
        iconBg: 'bg-emerald-500/15 border-emerald-500/30 text-emerald-500',
        githubUrl: 'https://github.com/ipan140/FE-LinkShortener',
        description: 'Platform URL shortener berkecepatan tinggi dengan smart routing, telemetri analitik real-time, frontend Astro 6 & Tailwind v4, serta backend Go 1.24, PostgreSQL, dan Redis.',
        tags: ['Astro', 'Go (Golang)', 'PostgreSQL', 'Redis', 'Tailwind v4']
    },
    {
        name: 'Smart Parking System (Monorepo IoT & AI)',
        type: 'IoT & Microservices',
        typeColor: 'green',
        icon: 'pi pi-car',
        iconBg: 'bg-sky-500/15 border-sky-500/30 text-sky-500',
        githubUrl: 'https://github.com/ipan140/Smart-Parking',
        description: 'Sistem parkir pintar terintegrasi arsitektur monorepo: IoT & Gate Controller Hub berbasis Go (MQTT, Echo, GORM) dipadukan dengan Core AI Brain berbasis FastAPI Python.',
        tags: ['Python', 'FastAPI', 'Go (Golang)', 'MQTT', 'IoT', 'Echo GORM']
    },
    {
        name: 'Learning Bahasa - Aksara Dunia & Audio Engine',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-language',
        iconBg: 'bg-indigo-500/15 border-indigo-500/30 text-indigo-500',
        githubUrl: 'https://github.com/ipan140/Learning-bahasa',
        description: 'Platform edukasi interaktif untuk mempelajari aksara asing dunia (Jepang, Korea, Arab, dll) dengan audio engine, frontend Astro responsif, dan backend Go Echo v4 Clean 5-Tier.',
        tags: ['Astro', 'Go (Golang)', 'Echo v4', 'Tailwind CSS', 'Clean Architecture']
    },
    {
        name: 'Bank Sampah Enterprise Ecosystem',
        type: 'Enterprise Backend',
        typeColor: 'purple',
        icon: 'pi pi-box',
        iconBg: 'bg-teal-500/15 border-teal-500/30 text-teal-500',
        githubUrl: 'https://github.com/ipan140/Bank-Sampah',
        description: 'Ekosistem pengelolaan bank sampah modern berbasis Modular Monolith Architecture dalam Go. Terkompilasi mandiri menjadi single deployable binary dengan performa tinggi.',
        tags: ['Go (Golang)', 'Modular Monolith', 'Enterprise', 'PostgreSQL', 'REST API']
    },
    {
        name: 'LinkKerjaku - Jobseeker & Recruitment Portal',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-briefcase',
        iconBg: 'bg-cyan-500/15 border-cyan-500/30 text-cyan-500',
        githubUrl: 'https://github.com/ipan140/FE-jobseeker',
        description: 'Portal karir dan pencarian kerja terintegrasi. Menghubungkan pelamar kerja dengan rekruter via filter karir, resume submission, frontend TypeScript, dan backend Laravel Blade.',
        tags: ['TypeScript', 'FastAPI', 'Laravel', 'Blade', 'Job Portal']
    },
    {
        name: 'ERP Enterprise Resource Planning System',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-server',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/Frontend-ERP',
        description: 'Sistem ERP terpadu untuk otomasi bisnis, inventaris stok, dan manajemen operasional dengan frontend Vue.js interaktif dan backend microservice Go & PHP.',
        tags: ['Vue.js', 'Go (Golang)', 'PHP', 'PostgreSQL', 'MySQL']
    },
    {
        name: 'POS Point of Sale & Dashboard System',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-shopping-bag',
        iconBg: 'bg-brand-pink/15 border-brand-pink/30 text-brand-pink',
        githubUrl: 'https://github.com/ipan140/dashboard-POS',
        description: 'Sistem kasir dan dashboard manajemen transaksi penjualan POS secara real-time dengan frontend responsif Vue.js dan backend cepat berbasis Go.',
        tags: ['Vue.js', 'Go (Golang)', 'REST API', 'POS Engine']
    },
    {
        name: 'Sakai Enterprise Admin Dashboard',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-objects-column',
        iconBg: 'bg-violet-500/15 border-violet-500/30 text-violet-500',
        githubUrl: 'https://github.com/ipan140/Sakai-laravel',
        description: 'Template dashboard administrasi komprehensif mengintegrasikan PrimeVue Sakai dengan backend Laravel RESTful authentication dan CRUD.',
        tags: ['Vue.js', 'Laravel', 'PrimeVue', 'Admin Panel']
    },
    {
        name: 'Aplikasi Buku Kas Keuangan',
        type: 'Web Application',
        typeColor: 'amber',
        icon: 'pi pi-wallet',
        iconBg: 'bg-green-500/15 border-green-500/30 text-green-500',
        githubUrl: 'https://github.com/ipan140/Aplikasi-Kas',
        description: 'Aplikasi pembukuan kas pemasukan dan pengeluaran keuangan usaha dengan laporan neraca otomatis, grafik arus kas, dan manajemen transaksi.',
        tags: ['PHP', 'MySQL', 'Cashflow', 'Finance']
    },
    {
        name: 'Top-Up Game Marketplace Multi-Platform',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-ticket',
        iconBg: 'bg-rose-500/15 border-rose-500/30 text-rose-500',
        githubUrl: 'https://github.com/ipan140/Top-up-game',
        description: 'Platform penjualan voucher game dengan backend Laravel Blade dan integrasi .NET Core untuk pemrosesan transaksi otomatis.',
        tags: ['Laravel', 'Blade', 'C#', '.NET Core', 'Payment API']
    },
    {
        name: '.NET Enterprise Web API Services',
        type: 'Backend API',
        typeColor: 'purple',
        icon: 'pi pi-database',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/test-api-net',
        description: 'Arsitektur backend Web API enterprise menggunakan C# dan ASP.NET Core dengan Entity Framework, controller endpoint terstandar, dan DTO mapping.',
        tags: ['C#', '.NET Core', 'ASP.NET', 'Web API', 'REST API']
    },
    {
        name: 'Sistem Ujian Sekolah Online (CBT)',
        type: 'Web Application',
        typeColor: 'amber',
        icon: 'pi pi-check-square',
        iconBg: 'bg-orange-500/15 border-orange-500/30 text-orange-500',
        githubUrl: 'https://github.com/ipan140/ujian-sekolah',
        description: 'Platform Computer-Based Testing (CBT) untuk pelaksanaan ujian sekolah secara real-time, manajemen bank soal, dan kalkulasi nilai otomatis.',
        tags: ['PHP', 'MySQL', 'Bootstrap', 'CBT Engine']
    },
    {
        name: 'Go Backend RESTful Clean Architecture',
        type: 'Backend API',
        typeColor: 'purple',
        icon: 'pi pi-code',
        iconBg: 'bg-cyan-500/15 border-cyan-500/30 text-cyan-500',
        githubUrl: 'https://github.com/ipan140/belajar-go-backend',
        description: 'Eksplorasi implementasi clean architecture, middleware security, otentikasi JWT, dan database ORM pada bahasa pemrograman Go (Golang).',
        tags: ['Go (Golang)', 'REST API', 'JWT', 'GORM', 'Clean Code']
    },
    {
        name: 'Sistem Peminjaman Buku Perpustakaan',
        type: 'Web Application',
        typeColor: 'amber',
        icon: 'pi pi-bookmark',
        iconBg: 'bg-amber-500/15 border-amber-500/30 text-amber-500',
        githubUrl: 'https://github.com/ipan140/Peminjaman-buku',
        description: 'Sistem otomasi perpustakaan untuk katalogisasi buku, pencatatan sirkulasi peminjaman/pengembalian, dan denda keterlambatan.',
        tags: ['PHP', 'MySQL', 'CRUD', 'Reporting']
    },
    {
        name: 'Sistem Antrean Poliklinik & Faskes',
        type: 'Web Application',
        typeColor: 'amber',
        icon: 'pi pi-users',
        iconBg: 'bg-red-500/15 border-red-500/30 text-red-500',
        githubUrl: 'https://github.com/ipan140/Antrian_poliklinik',
        description: 'Aplikasi antrean faskes poliklinik terstruktur dengan sistem kuota per dokter, pemanggilan nomor tiket, dan status pelayanan real-time.',
        tags: ['Laravel', 'Blade', 'MySQL', 'Queue System']
    },
    {
        name: 'Company Profile Pastijadi Solusindo',
        type: 'Website',
        typeColor: 'blue',
        icon: 'pi pi-globe',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/Company-profil-pastijadi',
        description: 'Website company profile resmi korporat yang menampilkan portofolio layanan, keunggulan solusi, dan form kontak konsultasi klien.',
        tags: ['Laravel', 'Blade', 'Tailwind CSS', 'SEO']
    },
    {
        name: 'TBN National Hackathon Project',
        type: 'Innovation',
        typeColor: 'green',
        icon: 'pi pi-bolt',
        iconBg: 'bg-yellow-500/15 border-yellow-500/30 text-yellow-500',
        githubUrl: 'https://github.com/ipan140/TBN-Hackaton',
        description: 'Proyek inovasi kompetitif yang dirancang dan diimplementasikan dalam batas waktu hackathon guna memecahkan tantangan industri digital.',
        tags: ['Laravel', 'Blade', 'UI/UX', 'Hackathon']
    },
    {
        name: 'Interactive Visual Comic Engine (Ren\'Py)',
        type: 'Game Dev',
        typeColor: 'purple',
        icon: 'pi pi-video',
        iconBg: 'bg-purple-500/15 border-purple-500/30 text-purple-500',
        githubUrl: 'https://github.com/ipan140/visual-comic-renpy',
        description: 'Visual novel dan komik interaktif bercabang dengan alur narasi dinamis berbasis mesin Ren\'Py dan scripting Python.',
        tags: ['Ren\'Py', 'Python', 'Game Engine', 'Interactive Story']
    },
    {
        name: 'GoFarm Mobile App (Capstone Project)',
        type: 'Mobile & UI/UX',
        typeColor: 'blue',
        icon: 'pi pi-mobile',
        iconBg: 'bg-lime-500/15 border-lime-500/30 text-lime-500',
        githubUrl: 'https://github.com/ipan140/Go-farm-mobile',
        description: 'Solusi mobile agrikultur modern untuk menghubungkan petani lokal langsung ke konsumen. Mencakup riset UI/UX dan implementasi React Native.',
        tags: ['JavaScript', 'React Native', 'Figma', 'UI/UX']
    },
    {
        name: 'Smart Urban Farming RFC Telemetry & Monitoring',
        type: 'IoT & Web',
        typeColor: 'green',
        icon: 'pi pi-wifi',
        iconBg: 'bg-emerald-500/15 border-emerald-500/30 text-emerald-500',
        githubUrl: 'https://github.com/ipan140/RFC-CODE',
        description: 'Sistem monitoring website dan telemetri IoT untuk Smart Urban Farming RFC Telkom University guna memantau nutrisi dan suhu secara real-time.',
        tags: ['PHP', 'IoT Integration', 'MySQL', 'Hardware Telemetry']
    },
    {
        name: 'Interactive Vue Dashboard Analytics & Testing',
        type: 'Frontend',
        typeColor: 'blue',
        icon: 'pi pi-chart-bar',
        iconBg: 'bg-sky-500/15 border-sky-500/30 text-sky-500',
        githubUrl: 'https://github.com/ipan140/dashboard-test-vue',
        description: 'Dashboard analitik interaktif berbasis Vue.js dengan data visualisasi metrik performa, pemantauan status, dan tata letak responsif modern.',
        tags: ['Vue.js', 'Vite', 'Tailwind CSS', 'Chart Analytics']
    },
    {
        name: 'Python Weather & Utilities Suite',
        type: 'Desktop App',
        typeColor: 'amber',
        icon: 'pi pi-cloud',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/aplikasi-weather-dan-sebagainya',
        description: 'Rangkaian aplikasi utilitas harian berbasis Python yang menyajikan prakiraan cuaca real-time dan kalkulator kegiatan terintegrasi.',
        tags: ['Python', 'Weather API', 'Tkinter', 'Desktop App']
    },
    {
        name: 'Arcade & Logic Mini Game Suite (Python)',
        type: 'Game Dev & Logic',
        typeColor: 'purple',
        icon: 'pi pi-play',
        iconBg: 'bg-rose-500/15 border-rose-500/30 text-rose-500',
        githubUrl: 'https://github.com/ipan140/Game-sederhana-python',
        description: 'Koleksi minigame interaktif dan simulasi logika arcade berbasis bahasa Python dengan struktur event-driven dan loop permainan.',
        tags: ['Python', 'Game Loop', 'Algorithm', 'Arcade']
    },
    {
        name: 'Cloud Computing & Virtualization Architecture',
        type: 'Cloud & System',
        typeColor: 'purple',
        icon: 'pi pi-cloud-upload',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        githubUrl: 'https://github.com/ipan140/Komputasi_awan_1',
        description: 'Implementasi arsitektur komputasi awan, virtualisasi server, dan pengujian throughput jaringan berbasis server backend terdistribusi.',
        tags: ['PHP', 'Cloud Architecture', 'Networking', 'Virtualization']
    },
    {
        name: 'Responsive Framework & Web Component Clone',
        type: 'Frontend',
        typeColor: 'blue',
        icon: 'pi pi-palette',
        iconBg: 'bg-indigo-500/15 border-indigo-500/30 text-indigo-500',
        githubUrl: 'https://github.com/ipan140/bootstrap-clone',
        description: 'Eksplorasi rancang bangun sistem grid responsif, flexbox utility classes, dan komponen UI modern menyerupai standar Bootstrap.',
        tags: ['HTML5', 'CSS3', 'Grid System', 'Responsive UI']
    },
    {
        name: 'Tugas Besar Desain Web & Styling Eksplorasi',
        type: 'Frontend',
        typeColor: 'blue',
        icon: 'pi pi-desktop',
        iconBg: 'bg-teal-500/15 border-teal-500/30 text-teal-500',
        githubUrl: 'https://github.com/ipan140/tubes',
        description: 'Proyek eksplorasi styling CSS murni, responsive layout, typography, dan micro-interaction untuk pengalaman antarmuka web modern.',
        tags: ['CSS3', 'HTML5', 'Web Design', 'Typography']
    },
    {
        name: 'Personal Portfolio & Interactive CV (Vue 3 + Vite)',
        type: 'Frontend',
        typeColor: 'brand',
        icon: 'pi pi-id-card',
        iconBg: 'bg-brand-pink/15 border-brand-pink/30 text-brand-pink',
        githubUrl: 'https://github.com/ipan140/Portofolio-vue',
        description: 'Website portofolio interaktif dan CV digital bertenaga Vue 3, Vite, Tailwind CSS, PrimeVue, dan live GitHub API telemetry.',
        tags: ['Vue 3', 'TypeScript', 'Tailwind CSS', 'Vite', 'PrimeVue']
    },
    {
        name: 'Career — Jobseeker Platform',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-briefcase',
        iconBg: 'bg-cyan-500/15 border-cyan-500/30 text-cyan-500',
        githubUrl: 'https://github.com/ipan140/FE-jobseeker',
        description: 'Website pencarian kerja dan portal karir mandiri (Career / Jobseeker) yang memudahkan pelamar menemukan lowongan, mengelola profil, serta melamar pekerjaan secara online.',
        tags: ['TypeScript', 'FastAPI', 'PostgreSQL', 'REST API']
    },
    {
        name: 'Blog Jurnal & Publikasi Platform',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-book',
        iconBg: 'bg-blue-500/15 border-blue-500/30 text-blue-500',
        description: 'Platform manajemen publikasi artikel dan jurnal teknis dengan antarmuka baca interaktif Vue.js serta backend content service TypeScript.',
        tags: ['Vue.js', 'TypeScript', 'Markdown', 'REST API']
    },
    {
        name: 'E-Commerce Platform & Store',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-shopping-cart',
        iconBg: 'bg-amber-500/15 border-amber-500/30 text-amber-500',
        description: 'Sistem e-commerce toko online dengan frontend responsif Vue.js dan backend microservices berbasis Go untuk pemrosesan order dan katalog cepat.',
        tags: ['Vue.js', 'Go (Golang)', 'Redis', 'REST API']
    },
    {
        name: 'Gemini AI Chatbot (Python)',
        type: 'AI & Web',
        typeColor: 'purple',
        icon: 'pi pi-sparkles',
        iconBg: 'bg-purple-500/15 border-purple-500/30 text-purple-500',
        description: 'Asisten percakapan cerdas berbasis web bertenaga Google Gemini AI dan Python untuk tanya jawab interaktif dan analisis teks.',
        tags: ['Python', 'Google Gemini API', 'AI Agent']
    },
    {
        name: 'Gemini AI Chatbot Mobile',
        type: 'AI & Mobile',
        typeColor: 'purple',
        icon: 'pi pi-mobile',
        iconBg: 'bg-violet-500/15 border-violet-500/30 text-violet-500',
        description: 'Aplikasi mobile asisten percakapan AI terintegrasi dengan Google Gemini API untuk pengalaman chat cepat di perangkat mobile.',
        tags: ['Mobile', 'Google Gemini API', 'AI Agent']
    },
    {
        name: 'Sistem Pengajuan Surat RT/RW',
        type: 'Fullstack (FE + BE)',
        typeColor: 'brand',
        icon: 'pi pi-building',
        iconBg: 'bg-emerald-500/15 border-emerald-500/30 text-emerald-500',
        description: 'Platform administrasi mandiri warga RT/RW terpadu. Menggabungkan frontend Astro modern yang cepat dan backend REST API TypeScript yang scalable.',
        tags: ['Astro', 'TypeScript', 'Tailwind CSS', 'REST API', 'Private Repo']
    }
]);

const filteredProjects = computed(() => {
    if (!searchQuery.value.trim()) return projects.value;
    const q = searchQuery.value.toLowerCase();
    return projects.value.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.description.toLowerCase().includes(q) ||
        p.tags.some(t => t.toLowerCase().includes(q)) ||
        p.type.toLowerCase().includes(q)
    );
});
</script>

<template>
    <div
        class="bg-surface-card dark:bg-surface-card-dark rounded-xl p-3.5 sm:p-5 border border-surface-border dark:border-surface-border-dark transition-colors overflow-hidden w-full min-w-0"
    >
        <!-- Header -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 sm:gap-3 mb-4 sm:mb-5">
            <div class="flex items-center gap-2.5 sm:gap-3">
                <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-gray-100 dark:bg-white/5 flex items-center justify-center shrink-0">
                    <i class="pi pi-desktop text-brand-pink text-[16px] sm:text-[18px]"></i>
                </div>
                <div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-text-main">My Projects Library</h3>
                    <p class="text-[10px] sm:text-[11px] text-text-muted">
                        Menampilkan {{ filteredProjects.length }} dari {{ projects.length }} projects terkurasi (FE & BE terpadu)
                    </p>
                </div>
            </div>

            <!-- Search Filter -->
            <div class="relative w-full sm:w-auto">
                <i class="pi pi-search absolute left-2.5 top-1/2 -translate-y-1/2 text-[10px] text-text-muted"></i>
                <input
                    v-model="searchQuery"
                    type="text"
                    placeholder="Cari project atau teknologi..."
                    class="pl-7 pr-3 py-1.5 rounded-lg bg-gray-100 dark:bg-white/5 border border-surface-border dark:border-surface-border-dark text-[11px] text-text-main placeholder:text-text-muted focus:outline-none focus:border-brand-pink transition-colors w-full sm:w-56"
                />
            </div>
        </div>

        <!-- Clean, Responsive Scrollable Projects List -->
        <div
            class="border border-surface-border dark:border-surface-border-dark rounded-xl max-h-[460px] overflow-y-auto overflow-x-hidden custom-scroll divide-y divide-surface-border dark:divide-surface-border-dark bg-white/20 dark:bg-white/[0.01] w-full"
        >
            <div
                v-for="(item, index) in filteredProjects"
                :key="item.name"
                :class="[
                    'group flex items-start sm:items-center gap-2.5 sm:gap-3.5 p-2.5 sm:p-3.5 transition-colors hover:bg-black/[0.02] dark:hover:bg-white/[0.04] w-full min-w-0',
                    { 'bg-surface-bg/40 dark:bg-white/[0.02]': index % 2 === 1 }
                ]"
            >
                <!-- Lightweight Theme-Colored Icon Box -->
                <div
                    :class="[
                        'w-9 h-9 sm:w-14 sm:h-14 rounded-lg sm:rounded-xl flex items-center justify-center shrink-0 border transition-transform duration-200 group-hover:scale-105 shadow-2xs mt-0.5 sm:mt-0',
                        item.iconBg
                    ]"
                >
                    <i :class="[item.icon, 'text-[15px] sm:text-[22px]']"></i>
                </div>

                <!-- Content Area -->
                <div class="flex flex-col justify-center gap-1 sm:gap-1.5 flex-1 min-w-0">
                    <!-- Title & Type Badge -->
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between items-start gap-1 sm:gap-2 w-full min-w-0">
                        <div class="min-w-0 w-full sm:flex-1">
                            <h4
                                class="text-[12px] sm:text-[13px] font-bold text-text-main group-hover:text-brand-pink transition-colors leading-snug break-words whitespace-normal"
                                :title="item.name"
                            >
                                <span>{{ item.name }}</span>
                                <a
                                    v-if="item.githubUrl"
                                    :href="item.githubUrl"
                                    target="_blank"
                                    class="inline-flex items-center text-text-muted hover:text-brand-pink transition-colors ml-1.5 p-0.5 align-middle"
                                    :title="'Buka repository ' + item.name"
                                    @click.stop
                                >
                                    <i class="pi pi-external-link text-[10px]"></i>
                                </a>
                            </h4>
                        </div>

                        <span
                            :class="[
                                'text-[7.5px] sm:text-[8px] font-semibold px-2 py-0.5 rounded-full shrink-0 uppercase tracking-wider whitespace-nowrap mt-0.5 sm:mt-0',
                                item.typeColor === 'brand' ? 'bg-brand-pink/15 text-brand-pink' :
                                item.typeColor === 'blue' ? 'bg-blue-500/15 text-blue-500' :
                                item.typeColor === 'green' ? 'bg-emerald-500/15 text-emerald-500' :
                                item.typeColor === 'purple' ? 'bg-purple-500/15 text-purple-500' :
                                'bg-amber-500/15 text-amber-500'
                            ]"
                        >
                            <span class="sm:hidden">{{ formatMobileType(item.type) }}</span>
                            <span class="hidden sm:inline">{{ item.type }}</span>
                        </span>
                    </div>

                    <!-- Description -->
                    <p class="text-[9.5px] sm:text-[10.5px] text-text-muted line-clamp-2 leading-relaxed break-words">
                        {{ item.description }}
                    </p>

                    <!-- Tech tags -->
                    <div class="flex flex-wrap items-center gap-1 mt-0.5">
                        <span
                            v-for="tag in item.tags"
                            :key="tag"
                            class="text-[7.5px] sm:text-[8px] font-medium bg-gray-100 dark:bg-white/5 text-text-muted px-1.5 py-0.5 rounded"
                        >
                            {{ tag }}
                        </span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.custom-scroll::-webkit-scrollbar {
    width: 5px;
}

.custom-scroll::-webkit-scrollbar-track {
    background: transparent;
}

.custom-scroll::-webkit-scrollbar-thumb {
    background: #e2e4e9;
    border-radius: 10px;
}

.dark .custom-scroll::-webkit-scrollbar-thumb,
[data-theme='dark'] .custom-scroll::-webkit-scrollbar-thumb,
[data-theme='dracula'] .custom-scroll::-webkit-scrollbar-thumb,
[data-theme='procyon'] .custom-scroll::-webkit-scrollbar-thumb {
    background: #252a36;
}

.custom-scroll::-webkit-scrollbar-thumb:hover {
    background: #cbd5e1;
}

.dark .custom-scroll::-webkit-scrollbar-thumb:hover,
[data-theme='dark'] .custom-scroll::-webkit-scrollbar-thumb:hover {
    background: #373e4d;
}
</style>
