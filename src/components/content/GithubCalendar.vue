<template>
    <div
        class="bg-surface-card dark:bg-surface-card-dark rounded-xl p-4 sm:p-5 border border-surface-border dark:border-surface-border-dark transition-colors">
        
        <!-- Top Card Header -->
        <div class="flex items-center justify-between mb-4">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-gray-100 dark:bg-white/5 flex items-center justify-center shrink-0">
                    <i class="pi pi-chart-line text-brand-pink text-[16px] sm:text-[18px]"></i>
                </div>
                <div>
                    <h3 class="text-[13px] sm:text-[14px] font-bold text-text-main">Repository Activity</h3>
                    <p class="text-[10px] sm:text-[11px] text-text-muted">GitHub Contributions & Activity Calendar</p>
                </div>
            </div>
            
            <a :href="`https://github.com/${username}`" target="_blank"
                class="flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg bg-gray-100 dark:bg-white/5 hover:bg-brand-pink/10 hover:text-brand-pink border border-surface-border dark:border-surface-border-dark text-[10px] sm:text-[11px] text-text-muted transition-colors">
                <i class="pi pi-github text-[12px]"></i>
                <span>@{{ username }}</span>
                <i class="pi pi-external-link text-[9px] sm:text-[10px]"></i>
            </a>
        </div>

        <!-- Main Body: Calendar on Left, Vertical Year Buttons on Right -->
        <div class="flex flex-col md:flex-row items-start gap-3 sm:gap-4">
            
            <!-- Left Area: Calendar Box -->
            <div class="flex-1 min-w-0 w-full">
                <!-- Subheader: Count and Settings -->
                <div class="flex items-center justify-between mb-2.5 px-0.5 sm:px-1 relative flex-wrap gap-2">
                    <h4 class="text-[13px] md:text-[14px] font-semibold text-text-main">
                        <span v-if="loading" class="animate-pulse">Loading contributions from GitHub...</span>
                        <span v-else-if="error" class="text-red-500">Failed to load GitHub activity</span>
                        <span v-else>{{ displayCount }} contributions {{ displayPeriodText }}</span>
                    </h4>
                    
                    <div class="relative">
                        <button @click="showSettings = !showSettings"
                            class="flex items-center gap-1.5 text-[10px] sm:text-[11px] text-text-muted hover:text-text-main transition-colors bg-transparent border-0 cursor-pointer p-0">
                            <span>Contribution settings</span>
                            <i class="pi pi-angle-down text-[10px] transition-transform duration-200" :class="{ 'rotate-180': showSettings }"></i>
                        </button>

                        <!-- Backdrop to dismiss dropdown on outside click -->
                        <div v-if="showSettings" @click="showSettings = false" class="fixed inset-0 z-20"></div>

                        <!-- GitHub Settings Dropdown (Aligned with GitHub) -->
                        <div v-if="showSettings"
                            class="absolute right-0 mt-2 w-72 sm:w-80 p-3 bg-white dark:bg-[#161b22] border border-gray-200 dark:border-[#30363d] rounded-xl shadow-2xl z-30 text-[11px] flex flex-col gap-1 select-none">
                            
                            <!-- Option 1: Private contributions -->
                            <div @click="togglePrivateContributions"
                                class="flex items-start gap-3 p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-white/5 cursor-pointer transition-colors">
                                <span class="w-4 flex justify-center text-brand-pink dark:text-blue-400 font-bold text-[13px] shrink-0">
                                    <span v-if="privateContributions">✓</span>
                                </span>
                                <div>
                                    <span class="font-bold text-gray-900 dark:text-white block text-[11px] leading-snug">
                                        Private contributions
                                    </span>
                                    <p class="text-[10px] text-gray-500 dark:text-gray-400 m-0 mt-0.5 leading-relaxed">
                                        {{ privateContributions
                                            ? 'Turning off private contributions will show only public activity on your profile.'
                                            : 'Turning on private contributions will show anonymized private activity on your profile.' }}
                                    </p>
                                </div>
                            </div>

                            <!-- Option 2: Activity overview -->
                            <div @click="toggleActivityOverview"
                                class="flex items-start gap-3 p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-white/5 cursor-pointer transition-colors">
                                <span class="w-4 flex justify-center text-brand-pink dark:text-blue-400 font-bold text-[13px] shrink-0">
                                    <span v-if="activityOverview">✓</span>
                                </span>
                                <div>
                                    <span class="font-bold text-gray-900 dark:text-white block text-[11px] leading-snug">
                                        Activity overview
                                    </span>
                                    <p class="text-[10px] text-gray-500 dark:text-gray-400 m-0 mt-0.5 leading-relaxed">
                                        {{ activityOverview
                                            ? 'Turning off the activity overview will hide the section on your profile.'
                                            : 'Turning on the activity overview will show the section on your profile.' }}
                                    </p>
                                </div>
                            </div>

                        </div>
                    </div>
                </div>

                <!-- Calendar Outer Box -->
                <div
                    class="relative rounded-xl border border-surface-border dark:border-surface-border-dark bg-white/20 dark:bg-white/5 p-3 sm:p-4 overflow-hidden">
                    
                    <!-- Skeleton Loader -->
                    <div v-if="loading" class="animate-pulse flex flex-col gap-3 py-2">
                        <div class="h-4 bg-gray-200 dark:bg-white/10 rounded w-1/3"></div>
                        <div class="h-28 bg-gray-200 dark:bg-white/10 rounded w-full"></div>
                        <div class="flex justify-between items-center">
                            <div class="h-3 bg-gray-200 dark:bg-white/10 rounded w-1/4"></div>
                            <div class="h-3 bg-gray-200 dark:bg-white/10 rounded w-1/4"></div>
                        </div>
                    </div>

                    <!-- Error state -->
                    <div v-else-if="error" class="py-12 text-center text-text-muted text-[12px]">
                        <i class="pi pi-exclamation-circle text-2xl text-red-400 mb-2 block"></i>
                        <p>Tidak dapat mengambil data kontribusi dari GitHub saat ini.</p>
                        <button @click="fetchContributions" class="mt-3 px-3 py-1.5 text-[11px] rounded bg-brand-pink text-white border-0 cursor-pointer">
                            Coba Lagi
                        </button>
                    </div>

                    <!-- Heatmap Grid: only the SVG grid scrolls horizontally -->
                    <div v-else>
                        <div class="overflow-x-auto custom-scroll pb-1 touch-pan-x">
                            <div class="w-full min-w-[690px] pr-2">
                                <svg viewBox="0 0 724 112" class="w-full h-auto block select-none overflow-visible" preserveAspectRatio="xMidYMid meet">
                                    <!-- Month labels -->
                                    <text v-for="(m, idx) in months" :key="idx" :x="m.x" y="9"
                                        class="text-[10px] fill-current text-text-muted font-sans" font-size="10">
                                        {{ m.name }}
                                    </text>

                                    <!-- Weekday labels -->
                                    <text x="2" y="37" class="text-[9px] fill-current text-text-muted font-sans" font-size="9">Mon</text>
                                    <text x="2" y="63" class="text-[9px] fill-current text-text-muted font-sans" font-size="9">Wed</text>
                                    <text x="2" y="89" class="text-[9px] fill-current text-text-muted font-sans" font-size="9">Fri</text>

                                    <!-- Heatmap cells -->
                                    <g v-for="(week, wIdx) in activeWeeks" :key="wIdx">
                                        <rect v-for="(day, dIdx) in week" :key="day.date"
                                            :x="24 + wIdx * 13"
                                            :y="16 + dIdx * 13"
                                            width="10"
                                            height="10"
                                            rx="2"
                                            ry="2"
                                            :class="['calendar-cell', `level-${day.level}`]"
                                            @mouseenter="handleMouseEnter($event, day)"
                                            @mouseleave="handleMouseLeave"
                                        />
                                    </g>
                                </svg>
                            </div>
                        </div>

                        <!-- Footer of Calendar Box: Outside scroll container, stays anchored & visible at all times! -->
                        <div v-if="activityOverview" class="flex items-center justify-between mt-3 text-[10px] text-text-muted pt-2 border-t border-surface-border/50 dark:border-surface-border-dark/50 transition-opacity">
                            <a href="https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/managing-contribution-settings-on-your-profile/why-are-my-contributions-not-showing-up-on-my-profile"
                                target="_blank"
                                class="hover:text-brand-pink transition-colors truncate pr-2">
                                Learn how we count contributions
                            </a>

                            <div class="flex items-center gap-1.5 shrink-0">
                                <span>Less</span>
                                <div class="flex items-center gap-1">
                                    <span class="w-[10px] h-[10px] rounded-[2px] calendar-cell level-0 inline-block"></span>
                                    <span class="w-[10px] h-[10px] rounded-[2px] calendar-cell level-1 inline-block"></span>
                                    <span class="w-[10px] h-[10px] rounded-[2px] calendar-cell level-2 inline-block"></span>
                                    <span class="w-[10px] h-[10px] rounded-[2px] calendar-cell level-3 inline-block"></span>
                                    <span class="w-[10px] h-[10px] rounded-[2px] calendar-cell level-4 inline-block"></span>
                                </div>
                                <span>More</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Area: Year Selection Buttons (Responsive layout) -->
            <div class="flex flex-row md:flex-col gap-1.5 shrink-0 w-full md:w-20 overflow-x-auto pb-1 md:pb-0 custom-scroll md:pt-7">
                <button
                    v-for="year in availableYears"
                    :key="year"
                    @click="selectedYear = year"
                    :class="[
                        'text-[11px] sm:text-[12px] font-semibold py-1.5 px-3 rounded-md transition-all cursor-pointer border-0 text-center shrink-0 md:shrink md:w-full',
                        selectedYear === year
                            ? 'bg-brand-pink text-white shadow-md'
                            : 'bg-transparent text-text-muted hover:text-text-main hover:bg-gray-100 dark:hover:bg-white/5'
                    ]">
                    {{ year }}
                </button>
            </div>
        </div>

        <!-- Floating Custom Tooltip -->
        <div v-if="tooltip.visible"
            class="pointer-events-none fixed z-50 px-2.5 py-1.5 rounded-lg bg-gray-900/95 text-white dark:bg-gray-800/95 dark:text-gray-100 text-[11px] font-medium shadow-xl border border-white/10 -translate-x-1/2 -translate-y-full backdrop-blur-sm transition-opacity"
            :style="{ left: `${tooltip.x}px`, top: `${tooltip.y - 8}px` }">
            <span class="font-semibold text-brand-pink">
                {{ tooltip.count === 0 ? 'No' : tooltip.count }}
                {{ tooltip.count === 1 ? 'contribution' : 'contributions' }}
            </span>
            <span class="text-gray-300"> on {{ tooltip.formattedDate }}</span>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

interface ContributionDay {
    date: string;
    count: number;
    level: number;
}

const username = 'ipan140';
const loading = ref(true);
const error = ref(false);
const showSettings = ref(false);

const currentYear = new Date().getFullYear();
const selectedYear = ref<string>(String(currentYear));

// Data kontribusi publik & data kontribusi lengkap (termasuk privat jika token aktif)
const publicContributions = ref<ContributionDay[]>([]);
const publicTotals = ref<Record<string, number>>({});
const privateIncludedContributions = ref<ContributionDay[]>([]);
const privateTotals = ref<Record<string, number>>({});

// Settings state persis GitHub
const privateContributions = ref(true);
const activityOverview = ref(true);

const togglePrivateContributions = () => {
    privateContributions.value = !privateContributions.value;
};

const toggleActivityOverview = () => {
    activityOverview.value = !activityOverview.value;
};

// Data aktif tergantung toggle "Private contributions"
const activeContributions = computed(() => {
    if (privateContributions.value && privateIncludedContributions.value.length > 0) {
        return privateIncludedContributions.value;
    }
    return publicContributions.value;
});

// Daftar tahun diambil secara dinamis dari data GitHub
const availableYears = computed(() => {
    const totals = privateContributions.value && Object.keys(privateTotals.value).length > 0
        ? privateTotals.value
        : publicTotals.value;
    const fromApi = Object.keys(totals).map(Number).filter(n => !isNaN(n));
    if (fromApi.length === 0) {
        return [String(currentYear), '2025', '2024', '2023'];
    }
    const highestYear = Math.max(...fromApi);
    const lowestYear = Math.min(...fromApi);
    const years: string[] = [];
    for (let y = highestYear; y >= lowestYear; y--) {
        years.push(String(y));
    }
    return years;
});

// Hitungan total kontribusi riil sesuai tahun yang dipilih & toggle aktif
const displayCount = computed(() => {
    if (privateContributions.value && privateTotals.value[selectedYear.value] !== undefined) {
        return privateTotals.value[selectedYear.value];
    }
    if (publicTotals.value[selectedYear.value] !== undefined) {
        return publicTotals.value[selectedYear.value];
    }
    const yearDays = activeContributions.value.filter(d => d.date.startsWith(selectedYear.value));
    return yearDays.reduce((sum, d) => sum + d.count, 0);
});

const displayPeriodText = computed(() => {
    return `in ${selectedYear.value}`;
});

// Hari-hari aktif untuk tahun yang dipilih dengan padding hari agar sejajar hari dalam seminggu
const activeDays = computed(() => {
    const yearDays = activeContributions.value.filter(d => d.date.startsWith(selectedYear.value));
    if (yearDays.length === 0) return [];

    // Urutkan tanggal dari awal tahun ke akhir tahun
    const sortedDays = [...yearDays].sort((a, b) => a.date.localeCompare(b.date));

    // Tambahkan padding di awal jika hari pertama tahun bukan hari Minggu (getDay() > 0)
    const firstDate = new Date(sortedDays[0].date + 'T00:00:00');
    const dayOfWeek = firstDate.getDay();
    const paddedDays: ContributionDay[] = [];
    for (let i = dayOfWeek; i > 0; i--) {
        const padD = new Date(firstDate);
        padD.setDate(padD.getDate() - i);
        paddedDays.push({
            date: padD.toISOString().split('T')[0] ?? '',
            count: 0,
            level: 0
        });
    }

    return [...paddedDays, ...sortedDays];
});

// Kelompokkan menjadi 53 minggu (masing-masing 7 hari)
const activeWeeks = computed(() => {
    const list: ContributionDay[][] = [];
    const days = activeDays.value;
    for (let i = 0; i < days.length; i += 7) {
        list.push(days.slice(i, i + 7));
    }
    return list;
});

// Label bulan yang sejajar secara akurat dengan posisi minggu & tidak terpotong di tepi kanan
const months = computed(() => {
    const labels: { name: string; x: number }[] = [];
    let lastMonth = '';
    activeWeeks.value.forEach((week, wIdx) => {
        const validDay = week.find(d => d.date.startsWith(selectedYear.value)) || week[0];
        if (validDay) {
            const d = new Date(validDay.date + 'T00:00:00');
            const m = d.toLocaleString('en-US', { month: 'short' });
            if (m !== lastMonth) {
                // Beri batas maksimum x agar bulan terakhir (Dec) tidak menyenggol tepi kanan
                const posX = Math.min(24 + wIdx * 13, 672);
                labels.push({
                    name: m,
                    x: posX
                });
                lastMonth = m;
            }
        }
    });
    return labels;
});

// Tooltip state
const tooltip = ref({
    visible: false,
    x: 0,
    y: 0,
    count: 0,
    formattedDate: ''
});

const formatDate = (dateStr: string) => {
    if (!dateStr) return '';
    const d = new Date(dateStr + 'T00:00:00');
    return d.toLocaleDateString('en-US', {
        month: 'short',
        day: 'numeric',
        year: 'numeric'
    });
};

const handleMouseEnter = (event: MouseEvent, day: ContributionDay) => {
    const target = event.target as SVGRectElement;
    const rect = target.getBoundingClientRect();
    tooltip.value = {
        visible: true,
        x: rect.left + rect.width / 2,
        y: rect.top,
        count: day.count,
        formattedDate: formatDate(day.date)
    };
};

const handleMouseLeave = () => {
    tooltip.value.visible = false;
};

// Ambil data kontribusi asli langsung dari GitHub API
const fetchContributions = async () => {
    loading.value = true;
    error.value = false;

    try {
        // 1. Ambil data kontribusi publik lengkap semua tahun
        const res = await fetch(`https://github-contributions-api.jogruber.de/v4/${username}`);
        if (res.ok) {
            const data = await res.json();
            if (data.contributions) {
                publicContributions.value = data.contributions;
            }
            if (data.total) {
                publicTotals.value = data.total;
                const years = Object.keys(data.total).map(Number).filter(n => !isNaN(n));
                if (years.length > 0) {
                    selectedYear.value = String(Math.max(...years));
                }
            }
        }

        // 2. Cek apakah ada Serverless Function Vercel (/api/contributions) dengan GITHUB_TOKEN
        // Ini memungkinkan mengambil commit private jika token dipasang di Vercel
        try {
            const privateRes = await fetch(`/api/contributions?username=${username}`);
            if (privateRes.ok) {
                const privateData = await privateRes.json();
                if (privateData && !privateData.fallback && privateData.contributions) {
                    const pYear = privateData.year || selectedYear.value;
                    privateTotals.value = {
                        ...publicTotals.value,
                        [pYear]: privateData.totalContributions
                    };
                    const otherYears = publicContributions.value.filter(d => !d.date.startsWith(pYear));
                    privateIncludedContributions.value = [...privateData.contributions, ...otherYears];
                }
            }
        } catch {
            // Abaikan jika /api/contributions tidak tersedia (misal di localhost tanpa Vercel CLI)
        }
    } catch (err) {
        console.error("Error fetching contributions from GitHub:", err);
        error.value = true;
    } finally {
        loading.value = false;
    }
};

onMounted(() => {
    fetchContributions();
});
</script>

<style scoped>
/* Base Cell */
.calendar-cell {
    transition: transform 0.15s ease, filter 0.15s ease, fill 0.3s ease, background-color 0.3s ease;
}

.calendar-cell:hover {
    filter: brightness(1.25);
    stroke: rgba(255, 255, 255, 0.4);
    stroke-width: 1px;
    cursor: pointer;
}

/* Level 0: Inactive Day */
.level-0 {
    fill: #ebedf0;
    background-color: #ebedf0;
}
.dark .level-0,
[data-theme='dark'] .level-0,
[data-theme='dracula'] .level-0,
[data-theme='procyon'] .level-0 {
    fill: #161b22;
    background-color: #161b22;
}

/* Light Theme: Levels 1-4 adapt to var(--theme-primary) dynamically! */
.level-1 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 28%, #ebedf0);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 28%, #ebedf0);
}
.level-2 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 52%, #ebedf0);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 52%, #ebedf0);
}
.level-3 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 76%, #ebedf0);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 76%, #ebedf0);
}
.level-4 {
    fill: var(--theme-primary, #22c55e);
    background-color: var(--theme-primary, #22c55e);
}

/* Dark Theme: Levels 1-4 adapt to var(--theme-primary) dynamically! */
.dark .level-1,
[data-theme='dark'] .level-1,
[data-theme='dracula'] .level-1,
[data-theme='procyon'] .level-1 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 28%, #161b22);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 28%, #161b22);
}
.dark .level-2,
[data-theme='dark'] .level-2,
[data-theme='dracula'] .level-2,
[data-theme='procyon'] .level-2 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 52%, #161b22);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 52%, #161b22);
}
.dark .level-3,
[data-theme='dark'] .level-3,
[data-theme='dracula'] .level-3,
[data-theme='procyon'] .level-3 {
    fill: color-mix(in srgb, var(--theme-primary, #22c55e) 76%, #161b22);
    background-color: color-mix(in srgb, var(--theme-primary, #22c55e) 76%, #161b22);
}
.dark .level-4,
[data-theme='dark'] .level-4,
[data-theme='dracula'] .level-4,
[data-theme='procyon'] .level-4 {
    fill: var(--theme-primary, #22c55e);
    background-color: var(--theme-primary, #22c55e);
}

.custom-scroll::-webkit-scrollbar {
    height: 5px;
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
</style>