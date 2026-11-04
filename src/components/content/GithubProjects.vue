<template>
    <div
        class="bg-surface-card dark:bg-surface-card-dark rounded-xl p-4 sm:p-5 border border-surface-border dark:border-surface-border-dark transition-colors">
        
        <!-- Header -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4 sm:mb-5">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-gray-100 dark:bg-white/5 flex items-center justify-center shrink-0">
                    <i class="pi pi-github text-brand-pink text-[16px] sm:text-[18px]"></i>
                </div>
                <div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-text-main">Github Projects</h3>
                    <p class="text-[10px] sm:text-[11px] text-text-muted">
                        {{ loading ? 'Loading repositories...' : `${filteredRepositories.length} Public Repositories (Lifetime)` }}
                    </p>
                </div>
            </div>

            <!-- Search / Filter input -->
            <div class="flex items-center gap-2">
                <div class="relative w-full sm:w-auto">
                    <i class="pi pi-search absolute left-2.5 top-1/2 -translate-y-1/2 text-[10px] text-text-muted"></i>
                    <input
                        v-model="searchQuery"
                        type="text"
                        placeholder="Search repository..."
                        class="w-full sm:w-44 pl-7 pr-3 py-1 rounded-lg bg-gray-100 dark:bg-white/5 border border-surface-border dark:border-surface-border-dark text-[11px] text-text-main placeholder:text-text-muted focus:outline-none focus:border-brand-pink transition-colors"
                    />
                </div>
            </div>
        </div>

        <!-- Repository Grid: 2 columns on mobile, 3 columns on desktop -->
        <div class="grid grid-cols-2 lg:grid-cols-3 gap-2.5 sm:gap-3 max-h-[440px] overflow-y-auto pr-1 sm:pr-2 custom-scroll">

            <template v-if="loading">
                <div v-for="i in 6" :key="i"
                    class="p-3 sm:p-3.5 border border-surface-border dark:border-surface-border-dark rounded-xl animate-pulse">
                    <div class="h-3 bg-gray-200 dark:bg-white/10 w-1/2 mb-3 rounded"></div>
                    <div class="h-2 bg-gray-200 dark:bg-white/10 w-full mb-2 rounded"></div>
                </div>
            </template>

            <template v-else-if="filteredRepositories.length === 0">
                <div class="col-span-full py-8 text-center text-text-muted text-[11px]">
                    <i class="pi pi-search text-2xl mb-2 opacity-50 block"></i>
                    Tidak ada repositori publik yang cocok dengan "{{ searchQuery }}".
                </div>
            </template>

            <template v-else>
                <div v-for="repo in filteredRepositories" :key="repo.id"
                    class="group p-2.5 sm:p-3.5 rounded-xl border border-surface-border dark:border-surface-border-dark bg-white/20 dark:bg-white/5 hover:border-brand-pink/50 transition-all flex flex-col justify-between gap-2 sm:gap-2.5 shadow-sm min-w-0">

                    <div class="min-w-0">
                        <div class="flex items-center justify-between gap-1 mb-1">
                            <div class="flex items-center gap-1.5 min-w-0 flex-1">
                                <i class="pi pi-book text-[10px] text-text-muted group-hover:text-brand-pink transition-colors shrink-0"></i>
                                <a :href="repo.html_url" target="_blank"
                                    class="text-[10px] sm:text-[11px] font-bold text-brand-blue dark:text-blue-400 group-hover:underline truncate block"
                                    :title="repo.name">
                                    {{ repo.name }}
                                </a>
                            </div>

                            <a :href="repo.html_url" target="_blank"
                                class="text-text-muted hover:text-brand-pink transition-colors shrink-0 p-0.5">
                                <i class="pi pi-external-link text-[9px] sm:text-[10px]"></i>
                            </a>
                        </div>

                        <p class="text-[9px] sm:text-[10px] text-text-muted leading-relaxed line-clamp-2">
                            {{ repo.description || 'Project description not provided.' }}
                        </p>
                    </div>

                    <div class="flex items-center justify-between mt-1 pt-1.5 border-t border-surface-border/40 dark:border-surface-border-dark/40">
                        <div class="flex items-center gap-2 text-[8.5px] sm:text-[9px] text-text-muted">
                            <span class="flex items-center gap-0.5">
                                <i class="pi pi-star-fill text-yellow-500 text-[8px]"></i> {{ repo.stargazers_count }}
                            </span>
                            <span class="flex items-center gap-0.5">
                                <i class="pi pi-directions text-[8px]"></i> {{ repo.forks_count }}
                            </span>
                        </div>
                        <div v-if="repo.language" class="flex items-center gap-1.5 shrink-0 min-w-0" :title="repo.language">
                            <Icon :icon="getLangIcon(repo.language)" class="w-3.5 h-3.5 shrink-0" />
                            <span class="text-[8.5px] sm:text-[9px] text-text-muted truncate max-w-[55px] sm:max-w-none">{{ repo.language }}</span>
                        </div>
                    </div>
                </div>
            </template>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { Icon } from '@iconify/vue';

interface Repository {
    id: number;
    name: string;
    html_url: string;
    description: string | null;
    language: string | null;
    stargazers_count: number;
    forks_count: number;
}

const username = 'ipan140';
const repositories = ref<Repository[]>([]);
const loading = ref(true);
const searchQuery = ref('');

const filteredRepositories = computed(() => {
    if (!searchQuery.value.trim()) return repositories.value;
    const q = searchQuery.value.toLowerCase();
    return repositories.value.filter(repo =>
        repo.name.toLowerCase().includes(q) ||
        (repo.description && repo.description.toLowerCase().includes(q)) ||
        (repo.language && repo.language.toLowerCase().includes(q))
    );
});

// Pemetaan komprehensif icon resmi semua bahasa pemrograman & teknologi GitHub (@iconify/vue)
const getLangIcon = (lang: string) => {
    if (!lang) return 'codicon:code';

    // Normalisasi string: hilangkan spasi dan tanda baca untuk pencocokan fleksibel
    const clean = lang.trim();

    const icons: Record<string, string> = {
        // --- Bahasa di repositori Anda (@ipan140) ---
        "Ren'Py": 'devicon:renpy',
        Renpy: 'devicon:renpy',
        Blade: 'devicon:laravel',
        PHP: 'logos:php',
        Python: 'logos:python',
        Go: 'logos:go',
        Golang: 'logos:go',
        HTML: 'logos:html-5',
        Vue: 'logos:vue',
        TypeScript: 'logos:typescript-icon',
        JavaScript: 'logos:javascript',
        Astro: 'devicon:astro',
        'C#': 'logos:c-sharp',
        CSharp: 'logos:c-sharp',
        CSS: 'logos:css-3',

        // --- Frontend & UI Frameworks ---
        React: 'logos:react',
        'React Native': 'logos:react',
        'Next.js': 'logos:nextjs-icon',
        NextJS: 'logos:nextjs-icon',
        Nuxt: 'logos:nuxt-icon',
        NuxtJS: 'logos:nuxt-icon',
        Svelte: 'logos:svelte-icon',
        Angular: 'logos:angular-icon',
        Solid: 'logos:solidjs-icon',
        'Tailwind CSS': 'logos:tailwindcss-icon',
        Tailwind: 'logos:tailwindcss-icon',
        Bootstrap: 'logos:bootstrap',
        SCSS: 'logos:sass',
        Sass: 'logos:sass',
        Less: 'logos:less',
        Stylus: 'logos:stylus',

        // --- Backend, Systems & General Purpose ---
        Java: 'logos:java',
        C: 'devicon:c',
        'C++': 'logos:c-plusplus',
        CPlusPlus: 'logos:c-plusplus',
        Rust: 'logos:rust',
        Ruby: 'logos:ruby',
        Kotlin: 'logos:kotlin-icon',
        Swift: 'logos:swift',
        Dart: 'logos:dart',
        Flutter: 'logos:flutter',
        Scala: 'logos:scala',
        Elixir: 'devicon:elixir',
        Clojure: 'logos:clojure',
        Haskell: 'logos:haskell-icon',
        Lua: 'logos:lua',
        Perl: 'logos:perl',
        R: 'logos:r-lang',
        Julia: 'devicon:julia',
        Zig: 'devicon:zig',
        Nim: 'devicon:nim',
        Fortran: 'devicon:fortran',
        Delphi: 'devicon:delphi',
        Pascal: 'devicon:delphi',
        Groovy: 'logos:groovy',
        CoffeeScript: 'logos:coffeescript',
        Solidity: 'devicon:solidity',
        MATLAB: 'devicon:matlab',
        WebAssembly: 'logos:webassembly',
        Wasm: 'logos:webassembly',

        // --- Shell & CLI Scripts ---
        Shell: 'logos:bash-icon',
        Bash: 'logos:bash-icon',
        Zsh: 'devicon:zsh',
        PowerShell: 'devicon:powershell',
        Batchfile: 'codicon:terminal',
        Batch: 'codicon:terminal',

        // --- Data, Database, Config & Markup ---
        SQL: 'devicon:mysql',
        MySQL: 'logos:mysql',
        PostgreSQL: 'logos:postgresql',
        PLpgSQL: 'logos:postgresql',
        MongoDB: 'logos:mongodb-icon',
        SQLite: 'logos:sqlite',
        Redis: 'logos:redis',
        GraphQL: 'logos:graphql',
        Prisma: 'logos:prisma',
        'Jupyter Notebook': 'logos:jupyter',
        Jupyter: 'logos:jupyter',
        Docker: 'logos:docker-icon',
        Dockerfile: 'logos:docker-icon',
        Markdown: 'logos:markdown',
        MDX: 'logos:mdx',
        LaTeX: 'devicon:latex',
        TeX: 'devicon:latex',
        JSON: 'logos:json',
        YAML: 'devicon:yaml',
        TOML: 'vscode-icons:file-type-toml',
        XML: 'vscode-icons:file-type-xml',
        Terraform: 'logos:terraform-icon',
        HCL: 'logos:terraform-icon',
        Nix: 'logos:nix',
        Vim: 'logos:vim',
        'Vim Script': 'logos:vim',
        'Emacs Lisp': 'logos:emacs',
        Arduino: 'logos:arduino'
    };

    // 1. Cek kecocokan langsung
    if (icons[clean]) return icons[clean];

    // 2. Cek kecocokan case-insensitive
    const lower = clean.toLowerCase();
    for (const [key, icon] of Object.entries(icons)) {
        if (key.toLowerCase() === lower) {
            return icon;
        }
    }

    // 3. Fallback jika tidak terdaftar
    return 'codicon:code';
};

// Fetch ALL lifetime public repositories with pagination
const fetchLifetimeRepos = async () => {
    const cacheKey = `gh_public_repos_${username}`;
    const cached = localStorage.getItem(cacheKey);

    if (cached) {
        try {
            const parsed = JSON.parse(cached);
            if (Array.isArray(parsed) && parsed.length > 0) {
                repositories.value = parsed;
                loading.value = false;
            }
        } catch {
            // ignore cache parse error
        }
    }

    try {
        const allRepos: Repository[] = [];
        let page = 1;
        let hasMore = true;

        while (hasMore) {
            const response = await fetch(`https://api.github.com/users/${username}/repos?per_page=100&page=${page}&sort=updated`);
            if (!response.ok) break;
            const data = await response.json();

            if (Array.isArray(data) && data.length > 0) {
                allRepos.push(...data);
                if (data.length < 100) {
                    hasMore = false;
                } else {
                    page++;
                }
            } else {
                hasMore = false;
            }
        }

        if (allRepos.length > 0) {
            repositories.value = allRepos;
            localStorage.setItem(cacheKey, JSON.stringify(allRepos));
        }
    } catch (error) {
        console.error("Error fetching lifetime repositories:", error);
    } finally {
        loading.value = false;
    }
};

onMounted(fetchLifetimeRepos);
</script>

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

.dark .custom-scroll::-webkit-scrollbar-thumb {
    background: #252a36;
}
</style>
