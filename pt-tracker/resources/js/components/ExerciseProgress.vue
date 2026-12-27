<script setup lang="ts">
import DropdownSelect from '@/components/DropdownSelect.vue';
import DropdownDetails from '@/components/DropdownDetails.vue';
import ChartCursor from '@/components/ChartCursor.vue';
import { computed, ref, watch } from 'vue';
import { api, displayDate, message } from '@/lib/tracker-api';
import type { Exercise } from '@/lib/tracker-api';
const props = defineProps<{ clientId: number }>();
type Point = {
    workout_id: number;
    date: string;
    workout_name: string;
    max_weight_kg: number | null;
    max_reps: number;
    working_sets: number;
};
type Result = {
    exercises: Exercise[];
    exercise_id: number | null;
    data: Point[];
};
const exercises = ref<Exercise[]>([]),
    points = ref<Point[]>([]);
const selected = ref<number | null>(null),
    error = ref('');
const loading = ref(true);
const metric = ref<'max_weight_kg' | 'max_reps' | 'working_sets'>(
    'max_weight_kg',
);
let version = 0;
const label = computed(() =>
    metric.value === 'max_weight_kg'
        ? 'Heaviest set (kg)'
        : metric.value === 'max_reps'
          ? 'Most reps in a set'
          : 'Volume (working sets)',
);
const chartPoints = computed(() =>
    points.value.filter((point) => point[metric.value] !== null),
);
const latest = computed(() => points.value.at(-1));
const scale = computed(() => {
    const values = chartPoints.value.map(
        (point) => point[metric.value] as number,
    );
    return values.length
        ? {
              low: Math.max(0, Math.min(...values) - 1),
              high: Math.max(...values) + 1,
          }
        : { low: 0, high: 1 };
});
const coordinates = computed(() => {
    const { low, high } = scale.value;
    return chartPoints.value.map((point, index) => ({
        ...point,
        x: 45 + (index / Math.max(1, chartPoints.value.length - 1)) * 610,
        y: 170 - (((point[metric.value] as number) - low) / (high - low)) * 130,
    }));
});
const line = computed(() =>
    coordinates.value.map((point) => point.x + ',' + point.y).join(' '),
);
const readings = computed(() => {
    const unit = {
        max_weight_kg: 'kg',
        max_reps: 'reps',
        working_sets: 'working sets',
    }[metric.value];
    return coordinates.value.map((point) => ({
        date: point.date,
        value: point[metric.value] + ' ' + unit,
        y: (point.y - 40) / 130,
    }));
});
async function load(reset = false) {
    const current = ++version;
    if (reset) {
        selected.value = null;
        points.value = [];
        exercises.value = [];
    }
    loading.value = true;
    error.value = '';
    try {
        const result = await api<Result>(
            '/api/clients/' +
                props.clientId +
                '/exercise-progress' +
                (selected.value ? '?exercise_id=' + selected.value : ''),
        );
        if (current !== version) return;
        exercises.value = result.exercises;
        selected.value = result.exercise_id;
        points.value = result.data;
    } catch (cause) {
        if (current === version) {
            points.value = [];
            error.value = message(cause);
        }
    } finally {
        if (current === version) loading.value = false;
    }
}
watch(
    () => props.clientId,
    () => {
        void load(true);
    },
    { immediate: true },
);
</script>
<template>
    <section class="panel exercise-progress">
        <div class="section-bar">
            <h2>Exercise progress</h2>
            <span class="eyebrow">YOUR LOGGED TRAINING</span>
        </div>
        <p v-if="error" class="notice" role="alert">
            {{ error }} <button class="text-link" @click="load()">Retry</button>
        </p>
        <label v-if="exercises.length" for="progress-exercise"
            >Exercise<DropdownSelect
                id="progress-exercise"
                v-model="selected"
                :disabled="loading"
                @change="load()"
            >
                <option
                    v-for="exercise in exercises"
                    :key="exercise.id"
                    :value="exercise.id"
                >
                    {{ exercise.exercise_name }}
                </option>
            </DropdownSelect></label
        >
        <p v-if="loading" class="loading-message" role="status">
            Loading exercise history…
        </p>
        <template v-else-if="points.length">
            <div class="progress-stats">
                <div>
                    <span>Latest heaviest set</span
                    ><strong
                        >{{ latest?.max_weight_kg ?? '—' }}
                        <small>kg</small></strong
                    >
                </div>
                <div>
                    <span>Latest most reps</span
                    ><strong>{{ latest?.max_reps }} <small>reps</small></strong>
                </div>
                <div>
                    <span>Latest volume</span
                    ><strong
                        >{{ latest?.working_sets }}
                        <small>working sets</small></strong
                    >
                </div>
            </div>
            <div
                class="row-actions progress-switch"
                role="group"
                aria-label="Chart measure"
            >
                <button
                    class="button button-small"
                    :class="{ 'button-secondary': metric !== 'max_weight_kg' }"
                    :aria-pressed="metric === 'max_weight_kg'"
                    @click="metric = 'max_weight_kg'"
                >
                    Weight</button
                ><button
                    class="button button-small"
                    :class="{ 'button-secondary': metric !== 'max_reps' }"
                    :aria-pressed="metric === 'max_reps'"
                    @click="metric = 'max_reps'"
                >
                    Reps
                </button>
                <button
                    class="button button-small"
                    :class="{ 'button-secondary': metric !== 'working_sets' }"
                    :aria-pressed="metric === 'working_sets'"
                    @click="metric = 'working_sets'"
                >
                    Working sets
                </button>
            </div>
            <p class="form-help">{{ label }}</p>
            <div v-if="chartPoints.length" class="reading-chart">
                <div class="reading-scale">
                    <span>{{ scale.high }}</span>
                    <span>{{ scale.low }}</span>
                </div>
                <svg
                    class="exercise-chart"
                    viewBox="45 40 610 130"
                    preserveAspectRatio="none"
                    role="img"
                    :aria-label="
                        label +
                        ' across ' +
                        chartPoints.length +
                        ' logged sessions. The table below contains each reading.'
                    "
                >
                    <path
                        d="M45 40H655M45 105H655M45 170H655"
                        fill="none"
                        stroke="var(--line)"
                        vector-effect="non-scaling-stroke"
                    />
                    <polyline
                        :key="metric"
                        class="chart-trace"
                        :points="line"
                        fill="none"
                        stroke="var(--accent)"
                        stroke-linejoin="round"
                        vector-effect="non-scaling-stroke"
                        stroke-width="2"
                    />
                    <g v-for="point in coordinates" :key="point.workout_id">
                        <path
                            :d="`M ${point.x} ${point.y} h0`"
                            stroke="var(--accent)"
                            stroke-width="8"
                            stroke-linecap="round"
                            vector-effect="non-scaling-stroke"
                        >
                            <title>
                                {{ displayDate(point.date) }}:
                                {{ point[metric] }}
                                {{
                                    metric === 'max_weight_kg'
                                        ? 'kg'
                                        : metric === 'max_reps'
                                          ? 'reps'
                                          : 'working sets'
                                }}
                            </title>
                        </path>
                    </g>
                </svg>
                <div class="reading-dates">
                    <span>{{ displayDate(chartPoints[0].date) }}</span>
                    <span>{{
                        displayDate(chartPoints[chartPoints.length - 1].date)
                    }}</span>
                </div>
                <ChartCursor :label="'Inspect ' + label" :readings="readings" />
            </div>
            <p v-else class="form-help">
                No recorded weights for these sessions. Choose reps or working
                sets to see progress.
            </p>
            <p class="form-help">
                Up to 60 logged sessions, ordered from oldest to newest. Only
                completed working sets with at least one rep are included. A
                completed set counts towards volume without a recorded weight.
                Weight and rep records can come from different sets.
            </p>
            <DropdownDetails class="progress-history">
                <template #summary>View session readings</template>
                <div class="table-scroll">
                    <table>
                        <caption class="form-help">
                            {{
                                label
                            }}
                            and training volume by session
                        </caption>
                        <thead>
                            <tr>
                                <th scope="col">Session</th>
                                <th scope="col">Heaviest set</th>
                                <th scope="col">Most reps</th>
                                <th scope="col">Volume (working sets)</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr
                                v-for="point in [...points].reverse()"
                                :key="point.workout_id"
                            >
                                <th scope="row">
                                    {{ displayDate(point.date)
                                    }}<span>{{ point.workout_name }}</span>
                                </th>
                                <td>
                                    {{
                                        point.max_weight_kg === null
                                            ? '—'
                                            : point.max_weight_kg + ' kg'
                                    }}
                                </td>
                                <td>{{ point.max_reps }}</td>
                                <td>{{ point.working_sets }}</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="form-help">
                    Volume is the number of completed working sets for this
                    exercise in each session. Programmed sets are working sets;
                    uncompleted and zero-rep sets are excluded.
                </p>
            </DropdownDetails>
        </template>
        <p v-else-if="!error" class="empty-state">
            No exercise history yet. Complete a working set with its reps to
            start tracking progress. Future sessions are shown here once their
            training date arrives.
        </p>
    </section>
</template>
