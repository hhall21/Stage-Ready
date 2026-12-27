<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { displayDate } from '@/lib/tracker-api';

const props = defineProps<{
    label: string;
    readings: { date: string; value: string; y: number | null }[];
}>();
const last = computed(() => props.readings.length - 1);
const index = ref(last.value);
const reading = computed(() => props.readings[index.value]);
watch([last, () => props.label], () => {
    index.value = last.value;
});

function inspect(event: PointerEvent) {
    if (event.pointerType !== 'mouse' || event.buttons) return;
    const { left, width } = (
        event.currentTarget as HTMLElement
    ).getBoundingClientRect();
    const fraction = Math.min(1, Math.max(0, (event.clientX - left) / width));
    index.value = Math.round(fraction * last.value);
}
</script>

<template>
    <template v-if="last > 0 && reading">
        <div class="chart-cursor">
            <input
                v-model.number="index"
                type="range"
                min="0"
                :max="last"
                :aria-label="label"
                :aria-valuetext="
                    displayDate(reading.date) + ', ' + reading.value
                "
                @pointermove="inspect"
            />
            <span
                class="cursor-guide"
                :style="{ left: (100 * index) / last + '%' }"
            >
                <span
                    v-if="reading.y !== null"
                    class="cursor-dot"
                    :style="{ top: reading.y * 100 + '%' }"
                ></span>
            </span>
        </div>
        <div class="reading-detail" aria-hidden="true">
            <time :datetime="reading.date">{{
                displayDate(reading.date)
            }}</time>
            <strong>{{ reading.value }}</strong>
        </div>
    </template>
</template>

<style scoped>
.chart-cursor {
    grid-area: 1 / 2;
    position: relative;
}
.chart-cursor input {
    position: absolute;
    inset: 0;
    height: 100%;
    padding: 0;
    opacity: 0;
    cursor: crosshair;
    touch-action: pan-y;
}
.chart-cursor:has(input:focus-visible) {
    outline: 2px solid var(--accent);
    outline-offset: 6px;
}
.cursor-guide {
    position: absolute;
    inset-block: 0;
    border-left: 1px dashed var(--control-line);
    pointer-events: none;
}
.cursor-dot {
    position: absolute;
    width: 12px;
    height: 12px;
    translate: -50% -50%;
    border-radius: 50%;
    border: 2px solid var(--surface);
    background: var(--accent);
    outline: 1px solid var(--accent);
    transition: scale 150ms var(--motion-ease);
}
.chart-cursor:is(:hover, :focus-within) .cursor-dot {
    scale: 1.25;
}
.reading-detail {
    grid-column: 1 / -1;
    display: flex;
    justify-content: space-between;
    gap: 0.25rem 1rem;
    flex-wrap: wrap;
    align-items: baseline;
    font-size: 0.9375rem;
}
.reading-detail strong {
    color: var(--text);
    font-weight: 600;
}
@media (max-width: 440px) {
    .reading-detail {
        flex-direction: column;
    }
}
</style>
