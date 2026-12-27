<script setup lang="ts">
import DropdownDetails from '@/components/DropdownDetails.vue';
import ChartCursor from '@/components/ChartCursor.vue';
import { computed } from 'vue';
import { displayDate } from '@/lib/tracker-api';
import type { WeightPoint } from '@/lib/tracker-api';
const props = defineProps<{ points: WeightPoint[] }>();
const current = computed(() => props.points.at(-1));
const observed = computed(() =>
    props.points.filter((point) => point.average_kg !== null),
);
const range = computed(() => {
    const values = observed.value.map((point) => point.average_kg as number);
    const min = Math.min(...values),
        max = Math.max(...values);
    return { min: min - 0.25, max: max + 0.25 };
});
const readings = computed(() =>
    props.points.map((point) => ({
        date: point.date,
        value:
            point.average_kg === null
                ? 'No readings'
                : `${point.average_kg.toFixed(2)} kg · ${point.readings} ${point.readings === 1 ? 'reading' : 'readings'}`,
        y:
            point.average_kg === null
                ? null
                : (range.value.max - point.average_kg) /
                  (range.value.max - range.value.min),
    })),
);
const segments = computed(() => {
    const paths: string[] = [];
    let path = '';
    readings.value.forEach((point, index) => {
        if (point.y === null) {
            if (path) paths.push(path + ' h0');
            path = '';
            return;
        }
        const x = 35 + (index / Math.max(1, props.points.length - 1)) * 630;
        const y = 35 + point.y * 125;
        path += (path ? ' L ' : 'M ') + x.toFixed(2) + ' ' + y.toFixed(2);
    });
    if (path) paths.push(path + ' h0');
    return paths;
});
const delta = computed(() => current.value?.change_from_7_days_ago_kg);
const trend = computed(() =>
    delta.value === null || delta.value === undefined
        ? 'More readings needed for comparison'
        : delta.value < 0
          ? 'Down from seven days ago'
          : delta.value > 0
            ? 'Up from seven days ago'
            : 'Unchanged from seven days ago',
);
</script>
<template>
    <section class="panel weight-trend">
        <div class="section-bar">
            <h2>Bodyweight trend</h2>
            <span class="eyebrow">ROLLING 7-DAY AVERAGE</span>
        </div>
        <div class="trend-stats">
            <div>
                <strong
                    >{{ current?.average_kg?.toFixed(2) ?? '—' }}
                    <small>kg</small></strong
                >
                <p>
                    {{ current?.readings ?? 0 }} recorded weigh-ins in the last
                    7 days
                </p>
            </div>
            <div>
                <strong
                    >{{
                        delta === null || delta === undefined
                            ? '—'
                            : (delta > 0 ? '+' : '') + delta.toFixed(2)
                    }}
                    <small v-if="delta !== null && delta !== undefined"
                        >kg</small
                    ></strong
                >
                <p>{{ trend }}</p>
            </div>
        </div>
        <div v-if="observed.length" class="reading-chart">
            <div class="reading-scale">
                <span>{{ range.max.toFixed(1) }} kg</span>
                <span>{{ range.min.toFixed(1) }} kg</span>
            </div>
            <svg
                class="trend-chart"
                viewBox="35 35 630 125"
                preserveAspectRatio="none"
                role="img"
                :aria-label="
                    'Rolling seven-day bodyweight trend. Current average: ' +
                    (current?.average_kg ?? 'no readings') +
                    ' kilograms. ' +
                    trend
                "
            >
                <path
                    d="M35 160H665M35 97H665M35 35H665"
                    fill="none"
                    stroke="var(--line)"
                    vector-effect="non-scaling-stroke"
                />
                <path
                    v-for="(path, index) in segments"
                    :key="index"
                    class="chart-trace"
                    :d="path"
                    stroke="var(--accent)"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    vector-effect="non-scaling-stroke"
                    stroke-width="2.5"
                    fill="none"
                />
            </svg>
            <div class="reading-dates">
                <span>{{ displayDate(points[0].date) }}</span>
                <span>{{ displayDate(points[points.length - 1].date) }}</span>
            </div>
            <ChartCursor
                label="Inspect daily bodyweight averages"
                :readings="readings"
            />
        </div>
        <p v-else class="form-help">
            Recorded bodyweights will appear here. Add a bodyweight to a daily
            check-in to start the trend.
        </p>
        <p class="form-help">
            Each point averages the recorded weigh-ins from that day and the six
            days before it. Missing weigh-ins are excluded. Gaps show periods
            with no readings.
        </p>
        <DropdownDetails v-if="observed.length" class="trend-history">
            <template #summary>View daily averages and reading counts</template>
            <div class="trend-table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th>Date</th>
                            <th>7-day average</th>
                            <th>Readings</th>
                            <th>Change vs 7 days earlier</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr
                            v-for="point in [...points].reverse()"
                            :key="point.date"
                        >
                            <td>{{ displayDate(point.date) }}</td>
                            <td>{{ point.average_kg?.toFixed(2) ?? '—' }}</td>
                            <td>{{ point.readings }}</td>
                            <td>
                                {{
                                    point.change_from_7_days_ago_kg?.toFixed(
                                        2,
                                    ) ?? '—'
                                }}
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </DropdownDetails>
    </section>
</template>
