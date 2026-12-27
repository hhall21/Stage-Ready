<script setup lang="ts">
import DropdownSelect from '@/components/DropdownSelect.vue';
import { onBeforeUnmount, ref, watch } from 'vue';
import { api, displayDate, localDate, message } from '@/lib/tracker-api';
import type { TrainingSchedule, Workout } from '@/lib/tracker-api';

const props = defineProps<{ clientId: number; canLog: boolean }>();
const emit = defineEmits<{ changed: [] }>();
const state = ref<TrainingSchedule | null>(null),
    date = ref(localDate());
const loading = ref(false),
    busy = ref(false),
    error = ref(''),
    success = ref('');
const selectedDay = ref<number | null>(null);
const changingDay = ref(false);
let version = 0;
onBeforeUnmount(() => version++);
function apply(data: TrainingSchedule) {
    state.value = data;
    selectedDay.value = data.selection ?? null;
}
async function load() {
    const current = ++version;
    date.value ||= localDate();
    loading.value = true;
    error.value = '';
    try {
        const result = await api<{ data: TrainingSchedule }>(
            `/api/clients/${props.clientId}/training-schedule?date=${date.value}`,
        );
        if (current === version) apply(result.data);
    } catch (cause) {
        if (current === version) {
            state.value = null;
            error.value = message(cause);
        }
    } finally {
        if (current === version) loading.value = false;
    }
}
async function select(day: number | null | undefined) {
    day ??= null;
    if (
        busy.value ||
        loading.value ||
        !props.canLog ||
        !state.value?.split ||
        state.value.history_locked
    )
        return;
    if (day === (state.value.selection ?? null)) return;
    const clientId = props.clientId;
    const current = ++version;
    busy.value = true;
    changingDay.value = true;
    error.value = success.value = '';
    try {
        const result = await api<{ data: TrainingSchedule }>(
            `/api/clients/${clientId}/training-schedule/selection`,
            'PUT',
            { date: state.value.date, day_number: day },
        );
        if (current === version) {
            apply(result.data);
            success.value =
                'Split updated. The following days now continue from your choice.';
            emit('changed');
        }
    } catch (cause) {
        if (current === version) {
            selectedDay.value = state.value?.selection ?? null;
            error.value = message(cause);
        }
    } finally {
        if (current === version) {
            busy.value = false;
            changingDay.value = false;
        }
    }
}
async function saveSet(
    set: Workout['workout_exercises'][number]['sets'][number],
) {
    const workout = state.value?.workout;
    if (!workout) return;
    await savePerformance(`/workouts/${workout.id}/sets/${set.id}`, {
        reps: set.reps === null || String(set.reps) === '' ? null : set.reps,
        weight: set.weight === '' ? null : set.weight,
        rir: set.rir === '' ? null : set.rir,
        completed: set.completed,
    });
}
async function savePerformance(path: string, payload: unknown) {
    const clientId = props.clientId;
    busy.value = true;
    error.value = success.value = '';
    try {
        await api(`/api/clients/${clientId}${path}`, 'PATCH', payload);
        if (clientId === props.clientId) {
            await load();
            success.value = 'Performance saved.';
            emit('changed');
        }
    } catch (cause) {
        if (clientId === props.clientId) error.value = message(cause);
    } finally {
        busy.value = false;
    }
}
watch(
    () => props.clientId,
    () => {
        state.value = null;
        busy.value = false;
        changingDay.value = false;
        date.value = localDate();
        success.value = '';
        void load();
    },
    { immediate: true },
);
defineExpose({ reload: load });
</script>

<template>
    <section class="panel training-day" aria-label="Scheduled training day">
        <div class="section-bar">
            <h2>
                {{
                    date === localDate()
                        ? 'Today’s workout'
                        : 'Scheduled workout'
                }}
            </h2>
            <label
                >Workout date<input
                    v-model="date"
                    type="date"
                    :max="canLog ? localDate() : undefined"
                    :disabled="loading || busy"
                    @change="load"
            /></label>
        </div>
        <p v-if="error" class="notice" role="alert">
            {{ error }}
            <button
                type="button"
                class="text-link"
                :disabled="busy || loading"
                @click="load"
            >
                Refresh
            </button>
        </p>
        <p v-if="success" class="notice" role="status">{{ success }}</p>
        <p v-if="loading" class="loading-message" role="status">
            Loading scheduled workout…
        </p>
        <template v-else-if="state">
            <template v-if="state.split">
                <h3>{{ state.day_name }}</h3>
                <p class="split-description">
                    {{ state.split.name }} ·
                    {{
                        state.is_extra_rest
                            ? 'Extra rest day'
                            : `Day ${state.day_number} of ${state.split.days.length}`
                    }}
                </p>
                <div class="split-track" aria-hidden="true">
                    <span
                        v-for="(day, index) in state.split.days"
                        :key="index"
                        :class="{
                            rest: day.is_rest_day,
                            current:
                                !state.is_extra_rest &&
                                index + 1 === state.day_number,
                        }"
                        :title="`Day ${index + 1} · ${day.is_rest_day ? 'Rest' : day.name}`"
                    ></span>
                </div>
                <p v-if="state.day_notes" class="record-notes">
                    {{ state.day_notes }}
                </p>
                <p v-if="state.is_rest_day" class="form-help">
                    {{
                        state.is_extra_rest
                            ? 'The split is paused for this day. The planned split day moves to tomorrow.'
                            : 'A planned rest day. The split continues with the next day tomorrow.'
                    }}
                </p>
                <p v-if="state.tomorrow" class="form-help">
                    Next day: {{ state.tomorrow.split_name }} · Day
                    {{ state.tomorrow.day_number }} / {{ state.tomorrow.name }}
                </p>
                <div v-if="canLog" class="split-selection">
                    <label
                        >What did you complete on this day?<DropdownSelect
                            v-model="selectedDay"
                            :disabled="busy || loading || state.history_locked"
                            @update:model-value="select"
                        >
                            <option :value="null">
                                Planned split (Day
                                {{ state.expected_day }})
                            </option>
                            <option :value="0">Extra rest — pause split</option>
                            <option
                                v-for="(day, index) in state.split.days"
                                :key="index"
                                :value="index + 1"
                            >
                                Day {{ index + 1 }} —
                                {{ day.is_rest_day ? 'Rest day' : day.name }}
                            </option>
                        </DropdownSelect></label
                    >

                    <p v-if="state.history_locked" class="form-help">
                        This workout has logged performance and keeps its
                        original split day.
                    </p>
                    <p v-if="!state.history_locked" class="form-help">
                        Your choice saves automatically. Choose before logging
                        any sets. Agree changes with your coach. Tomorrow
                        follows the selected day. Extra rest pauses the split.
                    </p>
                </div>
                <p v-if="changingDay" class="loading-message" role="status">
                    Updating training day…
                </p>
                <template v-else-if="state.workout">
                    <p
                        class="status-pill"
                        :class="{ complete: state.workout.completed }"
                    >
                        {{
                            state.workout.completed
                                ? 'Workout completed'
                                : 'Coach-prescribed workout'
                        }}
                    </p>
                    <div
                        v-for="entry in state.workout.workout_exercises"
                        :key="entry.id"
                        class="exercise-detail"
                    >
                        <h4>{{ entry.exercise.exercise_name }}</h4>
                        <p v-if="entry.notes" class="form-help">
                            {{ entry.notes }}
                        </p>
                        <div
                            v-for="(set, index) in entry.sets"
                            :key="set.id"
                            class="set-detail"
                        >
                            <form
                                v-if="canLog"
                                class="logged-set-grid"
                                @submit.prevent="saveSet(set)"
                            >
                                <span>Set {{ index + 1 }}</span>
                                <label
                                    >Reps<input
                                        v-model.number="set.reps"
                                        type="number"
                                        min="0"
                                        max="4294967295"
                                        step="1"
                                        :disabled="busy"
                                /></label>
                                <label
                                    >Weight (kg)<input
                                        v-model="set.weight"
                                        type="number"
                                        min="0"
                                        max="99999.99"
                                        step="0.01"
                                        :disabled="busy"
                                /></label>
                                <label
                                    >RIR<input
                                        v-model="set.rir"
                                        type="number"
                                        min="0"
                                        max="99.9"
                                        step="0.1"
                                        :disabled="busy"
                                /></label>
                                <label class="set-check"
                                    ><input
                                        v-model="set.completed"
                                        type="checkbox"
                                        :disabled="busy"
                                    />Done</label
                                >
                                <button
                                    class="button button-small button-secondary"
                                    :disabled="busy"
                                >
                                    Save set
                                </button>
                            </form>
                            <div v-else class="prescribed-set">
                                <span>Set {{ index + 1 }}</span>
                                <span>{{ set.reps ?? '—' }} reps</span>
                                <span>{{ set.weight ?? '—' }} kg</span>
                                <span>{{ set.rir ?? '—' }} RIR</span>
                                <span v-if="set.completed" class="set-done"
                                    >Done</span
                                >
                            </div>
                        </div>
                    </div>
                    <button
                        v-if="canLog"
                        class="button button-small"
                        :disabled="busy"
                        @click="
                            savePerformance(`/workouts/${state.workout.id}`, {
                                completed: !state.workout.completed,
                            })
                        "
                    >
                        {{
                            state.workout.completed
                                ? 'Mark not completed'
                                : 'Mark workout completed'
                        }}
                    </button>
                </template>
            </template>
            <p v-else-if="state.next_split" class="form-help">
                {{ state.next_split.name }} starts on
                {{ displayDate(state.next_split.start_date) }}.
                {{
                    canLog
                        ? 'Your first workout will appear then.'
                        : 'The client’s first workout will appear then.'
                }}
            </p>
            <p v-else class="form-help">
                {{
                    canLog
                        ? 'Your coach has not assigned a training split for this date. Your earlier workouts remain in your history.'
                        : 'Assign a training split and choose its start date to schedule this client’s workouts.'
                }}
            </p>
        </template>
    </section>
</template>
