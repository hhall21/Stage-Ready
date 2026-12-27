<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue';
import { vReveal } from '@/lib/motion';

const features = [
    {
        name: 'Training',
        icon: 'M4 7v10M8 4v16m8-16v16m4-13v10M1 12h3m4 0h8m4 0h3',
        text: 'Build a repeating split of 1–15 days. Compare prescribed sets, reps, load and reps in reserve with the session your client logs.',
        title: 'Upper body',
        sub: 'Day 2 of 5',
        labels: ['Exercise', 'Working sets', 'Load'],
        rows: [
            ['Bench press', '4 × 5', '100 kg'],
            ['Chest-supported row', '3 × 8', '60 kg'],
            ['Overhead press', '3 × 6', '45 kg'],
            ['Lateral raise', '3 × 12', '10 kg'],
        ],
        note: '13 working sets',
    },
    {
        name: 'Nutrition',
        icon: 'M3 3v5a4 4 0 0 0 8 0V3M7 3v18M20 21V3c-3 1-5 4-5 10h5',
        text: 'Set meal times for training and rest days. Review hunger, appetite and digestion with the plan your client followed.',
        title: 'Training day',
        sub: 'Meal plan',
        labels: ['Meal', 'Time', 'Calories'],
        rows: [
            ['Breakfast', '07:30', '620 kcal'],
            ['Lunch', '12:30', '780 kcal'],
            ['Pre-workout', '16:00', '350 kcal'],
            ['Dinner', '19:30', '850 kcal'],
        ],
        note: '2,600 kcal planned',
    },
    {
        name: 'Check-ins',
        icon: 'M8 5H5a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-3M8 3h8v5H8zM8 14l3 3 5-5',
        text: 'See bodyweight, sleep, stress, steps and notes together. Compare rolling seven-day averages and open the records behind each change.',
        title: 'Daily check-in',
        sub: 'Submitted',
        labels: ['Reading', 'Yesterday', 'Today'],
        rows: [
            ['Bodyweight', '82.6 kg', '82.4 kg'],
            ['Sleep', '7 h', '8 h'],
            ['Steps', '9,510', '10,260'],
            ['Energy', '3 / 5', '4 / 5'],
        ],
        note: '7-day average: 82.5 kg',
    },
    {
        name: 'Competition prep',
        icon: 'M8 2v4m8-4v4M4 4h16a1 1 0 0 1 1 1v15a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Zm-1 6h18M8 15l3 3 5-5',
        text: 'Plan cardio, posing rounds and vacuum holds. Review private pose photos and record feedback, flatness and fullness ratings. Publish reviews weekly in prep or fortnightly off-season.',
        title: 'Show preparation',
        sub: '6 weeks out',
        labels: ['Prescription', 'This week', 'Next week'],
        rows: [
            ['Cardio', '25 min', '30 min'],
            ['Posing', '3 rounds', '4 rounds'],
            ['Vacuum holds', '3 × 20 s', '3 × 25 s'],
            ['Practice', 'Daily', 'Daily'],
        ],
        note: 'Next review on Friday',
    },
];
const selected = ref(0);
const active = computed(() => features[selected.value]);
function openPrepExample() {
    if (window.location.hash === '#competition-prep') selected.value = 3;
}
onMounted(() => {
    openPrepExample();
    window.addEventListener('hashchange', openPrepExample);
});
onUnmounted(() => window.removeEventListener('hashchange', openPrepExample));
</script>
<template>
    <section id="features" class="showcase" aria-labelledby="features-title">
        <h2 id="features-title" v-reveal>One client workspace<span>.</span></h2>
        <div id="competition-prep" class="feature-layout">
            <div class="feature-list">
                <div
                    v-for="(feature, index) in features"
                    :key="feature.name"
                    class="feature"
                >
                    <button
                        type="button"
                        :aria-pressed="selected === index"
                        aria-controls="workspace-example"
                        @click="selected = index"
                    >
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <path :d="feature.icon" />
                        </svg>
                        {{ feature.name }}
                        <svg
                            class="pointer"
                            viewBox="0 0 24 24"
                            aria-hidden="true"
                        >
                            <path d="M4 12h16m-7-7 7 7-7 7" />
                        </svg>
                    </button>
                    <div
                        class="description"
                        :class="{ active: selected === index }"
                    >
                        <p>{{ feature.text }}</p>
                    </div>
                </div>
            </div>
            <div id="workspace-example" class="preview" v-reveal>
                <div class="demo-heading">
                    <span>Example client</span>
                    <span>{{ active.name }}</span>
                </div>
                <div
                    :key="active.name"
                    class="demo"
                    aria-live="polite"
                    aria-atomic="true"
                >
                    <div class="demo-title">
                        <h3>{{ active.title }}</h3>
                        <span>{{ active.sub }}</span>
                    </div>
                    <table>
                        <thead>
                            <tr>
                                <th
                                    v-for="label in active.labels"
                                    :key="label"
                                    scope="col"
                                >
                                    {{ label }}
                                </th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr
                                v-for="(row, i) in active.rows"
                                :key="row[0]"
                                :style="{ '--delay': i * 55 + 'ms' }"
                            >
                                <th scope="row">{{ row[0] }}</th>
                                <td>{{ row[1] }}</td>
                                <td>{{ row[2] }}</td>
                            </tr>
                        </tbody>
                    </table>
                    <div class="demo-note">
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <circle cx="12" cy="12" r="9" />
                            <path d="m8 12 3 3 5-6" />
                        </svg>
                        {{ active.note }}
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>
<style scoped>
.showcase {
    padding: clamp(64px, 7.5vw, 152px) var(--gutter);
    background: var(--surface);
    border-top: 1px solid var(--line);
    scroll-margin-top: var(--header-height);
}
h2 {
    font: 800 clamp(54px, 5.65vw, 106px)/0.9 var(--font-display);
    text-transform: uppercase;
    word-spacing: 0.04em;
    letter-spacing: -0.027em;
    text-wrap: balance;
}
h2 span {
    color: var(--accent);
}
.feature-layout {
    scroll-margin-top: calc(var(--header-height) + 24px);
    display: grid;
    grid-template-columns: minmax(0, 0.82fr) minmax(0, 1.25fr);
    gap: clamp(40px, 8vw, 140px);
    align-items: center;
    margin-top: clamp(34px, 4.6vw, 86px);
}
.feature {
    border-top: 1px solid var(--line);
}
.feature:last-child {
    border-bottom: 1px solid var(--line);
}
.feature button {
    display: flex;
    align-items: center;
    gap: clamp(14px, 1.55vw, 30px);
    width: 100%;
    text-align: left;
    padding: clamp(18px, 1.8vw, 32px) 0;
    color: var(--muted);
    font-size: clamp(21px, 2vw, 38px);
    font-weight: 600;
    letter-spacing: -0.03em;
    line-height: 1.2;
}
.feature button:hover,
.feature button[aria-pressed='true'] {
    color: var(--text);
}
svg {
    width: 1.05em;
    height: 1.05em;
    flex-shrink: 0;
    fill: none;
    stroke: currentColor;
    stroke-width: 1.65;
    stroke-linecap: round;
    stroke-linejoin: round;
}
.pointer {
    margin-left: auto;
    margin-right: 6px;
    transform: rotate(-45deg);
    transition: transform 0.3s var(--motion-ease);
}
button[aria-pressed='true'] .pointer {
    transform: rotate(0);
}
button[aria-pressed='true'] svg {
    color: var(--accent);
}
.description {
    display: grid;
    grid-template-rows: 0fr;
    visibility: hidden;
    opacity: 0;
    transition:
        grid-template-rows 0.42s var(--motion-ease),
        opacity 0.2s,
        visibility 0.42s;
}
.description.active {
    grid-template-rows: 1fr;
    visibility: visible;
    opacity: 1;
}
.description p {
    overflow: hidden;
    min-height: 0;
    font-size: clamp(16px, 1.17vw, 19px);
    line-height: 1.65;
    color: var(--muted);
    max-width: 47ch;
}
.description p::after {
    content: '';
    display: block;
    height: 24px;
}
.preview {
    min-width: 0;
    background: var(--ink);
    border: 1px solid var(--line);
    border-radius: 16px;
    font-size: clamp(14px, 1.1vw, 18px);
    --padding: clamp(20px, 2.6vw, 48px);
}
.demo-heading,
.demo-title,
.demo-note {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
}
.demo-heading {
    padding: 19px var(--padding);
    color: var(--muted);
    border-bottom: 1px solid var(--line);
    font-size: 0.92em;
}
.demo {
    padding: var(--padding);
}
.demo-title {
    margin-bottom: 24px;
}
.demo-title h3 {
    font-weight: 600;
    font-size: clamp(22px, 2vw, 36px);
    line-height: 1.15;
    letter-spacing: -0.03em;
}
.demo-title span {
    color: var(--accent);
    text-align: right;
}
.demo-note {
    color: var(--success);
    justify-content: flex-start;
    margin-top: 24px;
    font-weight: 500;
}
.demo-note svg {
    width: 20px;
    height: 20px;
}
table {
    border-collapse: collapse;
    width: 100%;
    line-height: 1.35;
}
th,
td {
    border-bottom: 1px solid var(--line);
    text-align: right;
    padding: 15px 6px;
    font-weight: 500;
}
th:last-child,
td:last-child {
    padding-right: 0;
}
th:first-child {
    text-align: left;
    padding-left: 0;
}
thead th {
    font-size: 0.9em;
    color: var(--muted);
}
tbody tr {
    animation: fill-row 450ms var(--delay) var(--motion-ease) both;
}
@keyframes fill-row {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: none;
    }
}
@media (max-width: 850px) {
    .showcase {
        padding-block: 56px;
    }
    h2 {
        font-size: clamp(46px, 11vw, 76px);
    }
    .feature-layout {
        grid-template-columns: 1fr;
        gap: 28px;
    }
    .description p {
        max-width: none;
    }
    button[aria-pressed='true'] .pointer {
        transform: rotate(90deg);
    }
}
@media (max-width: 480px) {
    .preview {
        --padding: 16px;
    }
    .demo-title {
        margin-bottom: 8px;
    }
    th,
    td {
        padding: 13px 4px;
    }
    .demo-heading {
        padding-block: 14px;
    }
    .demo-note {
        margin-top: 18px;
    }
}
@media (max-width: 360px) {
    .preview {
        --padding: 12px;
        font-size: 13px;
    }
    .demo-title h3 {
        font-size: 19px;
    }
}
</style>
