<script setup lang="ts">
import { computed, ref } from 'vue';

const series = [
    {
        label: 'Bench press',
        values: [
            95, 97.5, 97.5, 102.5, 100, 105, 102.5, 107.5, 110, 107.5, 112.5,
            115,
        ],
        unit: 'kg',
    },
    {
        label: 'Weekly volume',
        values: [32, 36, 38, 42, 32, 39, 44, 46, 48, 38, 48, 52],
        unit: 'sets',
    },
    {
        label: 'Bodyweight average',
        values: [
            85, 84.7, 84.8, 84.2, 84.4, 84.1, 83.6, 83.4, 83.5, 83.1, 82.6,
            82.4,
        ],
        unit: 'kg',
    },
];
const current = ref(0);
const metric = computed(() => series[current.value]);
const week = ref(12);
const value = computed(() => metric.value.values[week.value - 1]);
function inspect(event: PointerEvent) {
    if (event.pointerType !== 'mouse' || event.buttons) return;
    const { left, width } = (
        event.currentTarget as HTMLInputElement
    ).getBoundingClientRect();
    week.value =
        1 +
        Math.round(
            Math.max(0, Math.min(1, (event.clientX - left) / width)) * 11,
        );
}
const points = computed(() => {
    const { values } = metric.value;
    const min = Math.min(...values);
    const range = Math.max(...values) - min;
    return values.map((value, i) => [
        i * 20,
        58 - ((value - min) / range) * 49,
    ]);
});
</script>

<template>
    <aside
        class="progress-story"
        aria-label="Example client progress over twelve weeks"
    >
        <div class="story-body" :key="current">
            <div aria-live="polite" aria-atomic="true">
                <span class="metric-label">{{ metric.label }}</span>
                <strong
                    >{{ value }} <span>{{ metric.unit }}</span></strong
                >
            </div>
            <div class="plot">
                <svg viewBox="-6 0 232 70" aria-hidden="true">
                    <defs>
                        <linearGradient
                            id="trend-fill"
                            x1="0"
                            y1="0"
                            x2="0"
                            y2="1"
                        >
                            <stop
                                stop-color="currentColor"
                                stop-opacity=".28"
                            />
                            <stop
                                offset="1"
                                stop-color="currentColor"
                                stop-opacity="0"
                            />
                        </linearGradient>
                    </defs>
                    <path
                        v-for="y in [10, 35, 60]"
                        :key="y"
                        :d="'M0 ' + y + 'h220'"
                        stroke="currentColor"
                        stroke-opacity=".3"
                        stroke-dasharray="2 5"
                    />
                    <polygon
                        :points="[[0, 70], ...points, [220, 70]].join(' ')"
                        fill="url(#trend-fill)"
                    />
                    <polyline
                        :points="points.join(' ')"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2.5"
                        stroke-linejoin="round"
                        stroke-linecap="round"
                        pathLength="1"
                    />
                    <path
                        :d="'M' + points[week - 1][0] + ' 4v62'"
                        stroke="currentColor"
                        stroke-opacity=".6"
                    />
                    <circle
                        :cx="points[week - 1][0]"
                        :cy="points[week - 1][1]"
                        r="4"
                        fill="currentColor"
                    />
                </svg>
                <input
                    type="range"
                    v-model.number="week"
                    min="1"
                    max="12"
                    :aria-label="'Inspect weekly ' + metric.label.toLowerCase()"
                    :aria-valuetext="
                        'Week ' + week + ', ' + value + ' ' + metric.unit
                    "
                    @pointermove="inspect"
                />
            </div>
        </div>
        <div class="story-controls">
            <span>Example · Week {{ week }} of 12</span>
            <div class="story-pages">
                <button
                    v-for="(item, i) in series"
                    :key="item.label"
                    type="button"
                    :aria-label="
                        'Show ' + item.label.toLowerCase() + ' example'
                    "
                    :aria-pressed="current === i"
                    @click="current = i"
                ></button>
            </div>
        </div>
    </aside>
</template>

<style scoped>
.progress-story {
    width: clamp(294px, 26vw, 380px);
    padding: 16px 20px 0;
    background: rgb(8 14 22 / 80%);
    backdrop-filter: blur(14px);
    color: #fafcff;
    border: 1px solid #ffffff36;
    border-radius: 12px;
    --chart: #89c9ff;
}
[data-theme='light'] .progress-story {
    background: rgb(255 255 255 / 94%);
    color: var(--text);
    border-color: #ffffffa8;
    --chart: var(--accent);
}
.story-body,
.story-controls,
.story-pages {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.story-body {
    gap: 12px;
    animation: story-up 360ms var(--motion-ease);
}
.story-body > div:first-child {
    flex-shrink: 0;
}
.metric-label {
    font-size: 14px;
    font-weight: 500;
}
.story-body strong {
    display: block;
    font-size: 32px;
    line-height: 1.2;
    font-weight: 600;
    letter-spacing: -0.03em;
}
.story-body strong span {
    font-size: 17px;
    font-weight: 500;
    letter-spacing: 0;
}
.plot {
    position: relative;
    color: var(--chart);
    width: 54%;
    min-width: 0;
    min-height: 44px;
    display: grid;
    align-items: center;
}
.plot svg {
    width: 100%;
    overflow: visible;
}
.plot input {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    padding: 0;
    opacity: 0;
    cursor: crosshair;
    touch-action: pan-y;
}
.plot:has(input:focus-visible) {
    outline: 2px solid var(--chart);
    outline-offset: 4px;
}
.plot circle {
    transition: r 180ms;
}
.plot:is(:hover, :focus-within) circle {
    r: 6px;
}
.plot polyline {
    stroke-dasharray: 1;
    animation: draw-chart 1.35s var(--motion-ease);
}
.plot circle,
.plot polygon {
    animation: show-fill 700ms 400ms both;
}
.story-controls {
    font-size: 12px;
    color: #c3cfdc;
}
[data-theme='light'] .story-controls {
    color: var(--muted);
}
.story-pages button {
    width: 34px;
    height: 44px;
    display: grid;
    place-items: center;
}
.story-pages button::before {
    content: '';
    width: 26px;
    height: 3px;
    background: currentColor;
    opacity: 0.4;
    border-radius: 2px;
    transition:
        opacity 0.2s,
        background-color 0.2s,
        transform 0.2s;
}
.story-pages button:hover::before {
    transform: scaleY(1.65);
}
.story-pages button[aria-pressed='true']::before,
.story-pages button:hover::before {
    background: var(--chart);
    opacity: 1;
}
@keyframes draw-chart {
    from {
        stroke-dashoffset: 1;
    }
    to {
        stroke-dashoffset: 0;
    }
}
@keyframes show-fill {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}
@keyframes story-up {
    from {
        opacity: 0.3;
        transform: translateY(6px);
    }
    to {
        opacity: 1;
        transform: none;
    }
}
</style>
