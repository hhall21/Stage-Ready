<script setup lang="ts">
import DropdownSelect from '@/components/DropdownSelect.vue';
import { Head, Link, router } from '@inertiajs/vue3';
import { computed, nextTick, onMounted, ref } from 'vue';
import CheckInSection from '@/components/CheckInSection.vue';
import ClientManagement from '@/components/ClientManagement.vue';
import CoachingReviews from '@/components/CoachingReviews.vue';
import CoachingHandovers from '@/components/CoachingHandovers.vue';
import CoachDiscipline from '@/components/CoachDiscipline.vue';
import CompetitionsSection from '@/components/CompetitionsSection.vue';
import ExerciseProgress from '@/components/ExerciseProgress.vue';
import JordanPetersQuote from '@/components/JordanPetersQuote.vue';
import NutritionPlans from '@/components/NutritionPlans.vue';
import OverviewSection from '@/components/OverviewSection.vue';
import PracticePlans from '@/components/PracticePlans.vue';
import SiteHeader from '@/components/SiteHeader.vue';
import TrainingAnalytics from '@/components/TrainingAnalytics.vue';
import WeeklyHealth from '@/components/WeeklyHealth.vue';
import WorkoutsSection from '@/components/WorkoutsSection.vue';
import { jordanPetersQuotes } from '@/lib/jordan-peters-quotes';
import {
    allPages,
    api,
    ApiError,
    displayDate,
    localDate,
    message,
} from '@/lib/tracker-api';
import type { TrackerUser } from '@/lib/tracker-api';
const user = ref<TrackerUser | null>(null),
    clients = ref<TrackerUser[]>([]),
    selected = ref<number | null>(null);
type DashboardTab =
    | 'overview'
    | 'checkins'
    | 'workouts'
    | 'progress'
    | 'health'
    | 'nutrition'
    | 'practice'
    | 'reviews'
    | 'handover'
    | 'clients'
    | 'competitions';
const selectedTab = ref<DashboardTab>('overview');
const menuOpen = ref(false);
const menuButton = ref<HTMLButtonElement | null>(null);
const workspace = ref<HTMLElement | null>(null);
const sectionIcons: Record<DashboardTab, string> = {
    overview: 'M3 3h7v7H3zM14 3h7v7h-7zM3 14h7v7H3zM14 14h7v7h-7z',
    checkins: 'M8 5H5v16h14V5h-3M8 3h8v4H8zM8 14l3 3 5-6',
    workouts: 'M2 10v4m3-8v12m3-9v6m0-3h8m0-3v6m3-9v12m3-8v4',
    progress: 'M3 3v18h18M7 15l5-6 3 3 6-8m-5 0h5v5',
    health: 'M2 12h5l3-8 4 16 3-8h5',
    nutrition: 'M4 3v6a3 3 0 0 0 6 0V3M7 3v18M19 3c-4 3-5 7-5 11h5m0-11v18',
    practice:
        'M4 13a8 8 0 1 0 16 0 8 8 0 1 0-16 0M10 2h4m-2 0v3m6 2 2-2m-8 8 3-3',
    reviews: 'M3 4h18v13H9l-6 4zM7 9h10M7 13h6',
    handover: 'M5 2h9l5 5v15H5zM14 2v6h5M9 12h6m-6 4h5',
    clients:
        'M4 8a4 4 0 1 0 8 0 4 4 0 1 0-8 0M2 20v-1a6 5 0 0 1 12 0v1M16 4a4 4 0 0 1 0 8m1 3a5 5 0 0 1 5 5',
    competitions:
        'M6 3h12v5a6 6 0 0 1-12 0zM6 5H2v2q0 5 6 5m10-7h4v2q0 5-6 5m-4 2v6m-4 1h8',
};
const handoverOnly = computed(
    () =>
        user.value?.role === 'client' &&
        user.value.has_active_coaching !== true,
);
const tab = computed<DashboardTab>(() =>
    handoverOnly.value ? 'handover' : selectedTab.value,
);
const navigation = computed<{ id: DashboardTab; label: string }[]>(() => {
    if (!user.value) return [];
    if (handoverOnly.value)
        return [{ id: 'handover', label: 'Coaching handovers' }];
    return [
        { id: 'overview', label: 'Overview' },
        { id: 'checkins', label: 'Daily check-ins' },
        { id: 'workouts', label: 'Workouts' },
        {
            id: 'progress',
            label:
                user.value?.role === 'coach'
                    ? 'Training analytics'
                    : 'Exercise progress',
        },
        { id: 'health', label: 'Weekly health' },
        { id: 'nutrition', label: 'Meal plans' },
        { id: 'practice', label: 'Cardio and practice' },
        { id: 'reviews', label: 'Coach reviews' },
        ...(user.value?.role === 'client'
            ? [{ id: 'handover' as const, label: 'Coaching handovers' }]
            : []),
        ...(user.value?.role === 'coach'
            ? [
                  { id: 'clients' as const, label: 'Clients' },
                  {
                      id: 'competitions' as const,
                      label: 'Competitions',
                  },
              ]
            : []),
    ];
});

const loading = ref(true),
    saving = ref(false),
    error = ref('');
const activeClient = computed(() =>
    user.value?.role === 'client'
        ? user.value
        : clients.value.find((client) => client.id === selected.value),
);
const heading = computed(() => {
    const coach = user.value?.role === 'coach';
    const headings: Record<DashboardTab, string> = {
        overview: coach ? 'Client overview' : 'Your daily overview',
        checkins: coach ? 'Client check-ins' : 'Your daily check-in',
        workouts: coach ? 'Training plans and logs' : 'Your workouts',
        progress: coach ? 'Training analytics' : 'Your exercise progress',
        health: coach ? 'Client health readings' : 'Your health readings',
        nutrition: coach ? 'Client meal plans' : 'Your meal plans',
        practice: 'Cardio and practice',
        reviews: coach ? 'Client reviews' : 'Your coach’s feedback',
        handover: 'Your coaching handovers',
        clients: 'Your clients',
        competitions: 'Client competitions',
    };
    return headings[tab.value];
});
function handleError(cause: unknown) {
    error.value = message(cause);
    if (cause instanceof ApiError && cause.status === 401)
        router.visit('/login');
}
async function initialize() {
    loading.value = true;
    error.value = '';
    try {
        user.value = (await api<{ data: TrackerUser }>('/api/user')).data;
        if (user.value.role === 'coach')
            clients.value = await allPages<TrackerUser>('/api/clients');
        selected.value =
            user.value.role === 'client'
                ? user.value.id
                : (clients.value[0]?.id ?? null);
    } catch (cause) {
        handleError(cause);
    } finally {
        loading.value = false;
    }
}
async function refreshClients() {
    clients.value = await allPages<TrackerUser>('/api/clients');
    if (!clients.value.some((client) => client.id === selected.value))
        selected.value = clients.value[0]?.id ?? null;
}
function closeMenu() {
    if (!menuOpen.value) return;
    menuOpen.value = false;
    menuButton.value?.focus();
}
function leaveMenu(event: FocusEvent) {
    if (
        event.relatedTarget instanceof Node &&
        !(event.currentTarget as HTMLElement).contains(event.relatedTarget)
    )
        menuOpen.value = false;
}
async function selectTab(next: DashboardTab) {
    if (!navigation.value.some((item) => item.id === next)) return;
    menuOpen.value = false;
    selectedTab.value = next;
    await nextTick();
    workspace.value?.focus({ preventScroll: true });
    window.scrollTo({ top: 0, behavior: 'instant' });
}
function openClient(id: number) {
    selected.value = id;
    void selectTab('overview');
}
async function logout() {
    saving.value = true;
    try {
        await api('/api/logout', 'POST');
        router.visit('/login');
    } catch (cause) {
        handleError(cause);
        saving.value = false;
    }
}
onMounted(initialize);
</script>
<template>
    <Head
        :title="
            handoverOnly
                ? 'Coaching handovers'
                : user?.role === 'coach'
                  ? 'Coach workspace'
                  : 'Your training space'
        "
    />
    <SiteHeader dashboard skip-target="#main-content">
        <Link v-if="user?.role === 'coach'" href="/payment">Billing</Link>
        <button class="text-link" :disabled="saving" @click="logout">
            {{ saving ? 'Signing out…' : 'Sign out' }}
        </button>
    </SiteHeader>
    <div class="dashboard-layout">
        <aside class="sidebar" @keydown.esc="closeMenu" @focusout="leaveMenu">
            <div class="workspace-nav">
                <button
                    v-if="navigation.length > 1"
                    ref="menuButton"
                    type="button"
                    class="workspace-menu"
                    aria-controls="workspace-navigation"
                    :aria-expanded="menuOpen"
                    @click="menuOpen = !menuOpen"
                >
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                        <path :d="sectionIcons[tab]" />
                    </svg>
                    <span>{{
                        navigation.find((item) => item.id === tab)?.label
                    }}</span>
                    {{ menuOpen ? 'Close' : 'Sections' }}
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                        <path d="M6 9l6 6 6-6" />
                    </svg>
                </button>
                <nav
                    id="workspace-navigation"
                    aria-label="Dashboard navigation"
                    :class="{ 'is-open': menuOpen }"
                >
                    <button
                        v-for="item in navigation"
                        :key="item.id"
                        type="button"
                        :data-section="item.id"
                        :class="{ active: tab === item.id }"
                        :aria-current="tab === item.id ? 'page' : undefined"
                        @click="selectTab(item.id)"
                    >
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <path :d="sectionIcons[item.id]" />
                        </svg>
                        {{ item.label }}
                        <span
                            v-if="item.id === 'clients'"
                            class="client-count"
                            aria-hidden="true"
                            >{{ clients.length }}</span
                        >
                    </button>
                </nav>
                <div v-if="!handoverOnly" class="sidebar-bottom">
                    <JordanPetersQuote
                        :quote="jordanPetersQuotes.recovery"
                        variant="compact"
                    />
                </div>
            </div>
        </aside>
        <main
            id="main-content"
            ref="workspace"
            class="dashboard-main"
            :data-section="tab"
            tabindex="-1"
        >
            <header class="workspace-heading">
                <div>
                    <h1 :key="tab" class="workspace-title" aria-live="polite">
                        {{ user ? heading : 'Workspace' }}
                    </h1>
                    <p v-if="user" class="workspace-date">
                        <span v-if="tab === 'overview'"
                            >Welcome back, {{ user.name.split(' ')[0] }}.</span
                        >
                        <time :datetime="localDate()">{{
                            displayDate(localDate())
                        }}</time>
                    </p>
                </div>
                <div
                    v-if="
                        user?.role === 'coach' &&
                        tab !== 'clients' &&
                        tab !== 'competitions' &&
                        clients.length
                    "
                    class="client-picker"
                >
                    <label for="client-select">Assigned client</label>
                    <DropdownSelect
                        id="client-select"
                        v-model="selected"
                        :disabled="loading || saving"
                    >
                        <option
                            v-for="client in clients"
                            :key="client.id"
                            :value="client.id"
                        >
                            {{ client.name }}
                        </option>
                    </DropdownSelect>
                </div>
            </header>
            <p v-if="error" class="notice" role="alert">
                {{ error }}
                <button
                    class="text-link"
                    :disabled="loading"
                    @click="initialize"
                >
                    Retry
                </button>
            </p>
            <p v-if="user?.has_suspended_coaching" class="notice" role="status">
                Your coach’s membership is unpaid, so coaching features are
                paused. If payment is not restored within seven days of access
                expiring, eligible coaching data will be removed after your
                handover is prepared. You can still open available handovers.
            </p>
            <template v-if="user?.role === 'coach' && tab === 'clients'">
                <CoachDiscipline :user="user" />
                <ClientManagement
                    data-section="clients"
                    :clients="clients"
                    :refresh-clients="refreshClients"
                    @open-client="openClient"
                />
            </template>
            <p v-else-if="loading" class="loading-message" role="status">
                Loading your records…
            </p>
            <CompetitionsSection
                v-else-if="user?.role === 'coach' && tab === 'competitions'"
                :clients="clients"
            />
            <CoachingHandovers
                v-else-if="user?.role === 'client' && tab === 'handover'"
            />
            <div v-else-if="!selected" class="empty-state">
                <h2>
                    {{
                        user?.role === 'coach'
                            ? 'No clients yet'
                            : 'No client selected'
                    }}
                </h2>
                <p>
                    {{
                        user?.role === 'coach'
                            ? 'Invite your first client to start coaching. Their access begins as soon as they join.'
                            : 'Sign in to access your training records.'
                    }}
                </p>
                <button
                    v-if="user?.role === 'coach'"
                    class="button button-small"
                    @click="selectTab('clients')"
                >
                    Manage clients
                </button>
            </div>
            <template v-else-if="user && activeClient">
                <div :key="selected ?? 0" class="workspace-content">
                    <OverviewSection
                        v-if="tab === 'overview'"
                        :client="activeClient"
                        :user="user"
                        @open="selectTab"
                    />
                    <CheckInSection
                        v-else-if="tab === 'checkins'"
                        :client-id="activeClient.id"
                        :user="user"
                    />
                    <WorkoutsSection
                        v-else-if="tab === 'workouts'"
                        :client-id="activeClient.id"
                        :user="user"
                    />
                    <TrainingAnalytics
                        v-else-if="tab === 'progress' && user.role === 'coach'"
                        :client-id="activeClient.id"
                    />
                    <ExerciseProgress
                        v-else-if="tab === 'progress'"
                        :client-id="activeClient.id"
                    />
                    <WeeklyHealth
                        v-else-if="tab === 'health'"
                        :client-id="activeClient.id"
                        :is-coach="user.role === 'coach'"
                    />
                    <NutritionPlans
                        v-else-if="tab === 'nutrition'"
                        :client-id="activeClient.id"
                        :coach-id="user.role === 'coach' ? user.id : null"
                    />
                    <PracticePlans
                        v-else-if="tab === 'practice'"
                        :client-id="activeClient.id"
                        :coach-id="user.role === 'coach' ? user.id : null"
                    />
                    <CoachingReviews
                        v-else-if="tab === 'reviews'"
                        :client-id="activeClient.id"
                        :coach-id="user.role === 'coach' ? user.id : null"
                    />
                </div>
            </template>
        </main>
    </div>
</template>
