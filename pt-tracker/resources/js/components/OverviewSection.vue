<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import BodyweightTrend from '@/components/BodyweightTrend.vue';
import CoachingReviews from '@/components/CoachingReviews.vue';
import TrainingDayPanel from '@/components/TrainingDayPanel.vue';
import WeeklyHealth from '@/components/WeeklyHealth.vue';
import { api, displayDate, message } from '@/lib/tracker-api';
import type {
    CheckIn,
    Page,
    TrackerUser,
    Workout,
    WeightPoint,
} from '@/lib/tracker-api';
const props = defineProps<{ client: TrackerUser; user: TrackerUser }>();
const emit = defineEmits<{
    open: [section: 'checkins' | 'workouts' | 'health' | 'reviews'];
}>();
const client = props.client,
    user = props.user,
    selected = client.id;
const canCheckIn = computed(() => user.role === 'client');
const posingEnabled = ref(false);
const checkins = ref<CheckIn[]>([]),
    workouts = ref<Workout[]>([]),
    weightPoints = ref<WeightPoint[]>([]);
const checkTotal = ref(0),
    workoutTotal = ref(0),
    loading = ref(true),
    error = ref('');
const latest = computed(() =>
    checkins.value.find((record) => record.bodyweight !== null),
);
let version = 0;
async function loadRecords() {
    const request = ++version;
    loading.value = true;
    error.value = '';
    try {
        const [checks, training, trend] = await Promise.all([
            api<Page<CheckIn> & { posing_enabled: boolean }>(
                '/api/clients/' + client.id + '/daily-check-ins',
            ),
            api<Page<Workout>>('/api/clients/' + client.id + '/workouts'),
            api<{ data: WeightPoint[] }>(
                '/api/clients/' + client.id + '/bodyweight-trend',
            ),
        ]);
        if (request !== version) return;
        posingEnabled.value = checks.posing_enabled;
        checkins.value = checks.data;
        workouts.value = training.data;
        weightPoints.value = trend.data;
        checkTotal.value = checks.total;
        workoutTotal.value = training.total;
    } catch (cause) {
        if (request === version) error.value = message(cause);
    } finally {
        if (request === version) loading.value = false;
    }
}
onMounted(loadRecords);
onBeforeUnmount(() => version++);
</script>
<template>
    <section class="daily-overview" aria-label="Client overview">
        <div class="overview-primary">
            <TrainingDayPanel
                data-section="workouts"
                v-if="selected"
                :key="'today-' + selected"
                :client-id="selected"
                :can-log="canCheckIn"
                @changed="loadRecords"
            />
            <div class="overview-agenda">
                <section class="overview-action">
                    <h2>
                        {{ canCheckIn ? 'Daily check-in' : 'Training plan' }}
                    </h2>
                    <p class="form-help">
                        {{
                            canCheckIn
                                ? 'Record today’s measurements and notes. Every field is optional.'
                                : 'Review prescribed sessions and update upcoming training.'
                        }}
                    </p>
                    <button
                        class="button button-small"
                        @click="
                            emit('open', canCheckIn ? 'checkins' : 'workouts')
                        "
                    >
                        {{
                            canCheckIn
                                ? posingEnabled
                                    ? 'Open check-in and poses'
                                    : 'Record check-in'
                                : 'Plan client training'
                        }}
                        <svg
                            width="18"
                            height="18"
                            viewBox="0 0 24 24"
                            fill="none"
                            stroke="currentColor"
                            stroke-width="1.8"
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            aria-hidden="true"
                        >
                            <path d="M3 12h17m-7-7 7 7-7 7" />
                        </svg>
                    </button>
                </section>
                <CoachingReviews
                    data-section="reviews"
                    :client-id="client.id"
                    :coach-id="user.role === 'coach' ? user.id : null"
                    compact
                    @open="emit('open', 'reviews')"
                />
                <WeeklyHealth
                    data-section="health"
                    :client-id="client.id"
                    :is-coach="user.role === 'coach'"
                    compact
                    @open="emit('open', 'health')"
                />
            </div>
        </div>
        <p v-if="error" class="notice" role="alert">
            {{ error }}
            <button class="text-link" :disabled="loading" @click="loadRecords">
                Retry
            </button>
        </p>
        <p v-else-if="loading" class="loading-message" role="status">
            Loading records…
        </p>
        <template v-else>
            <dl class="overview-records">
                <div>
                    <dt>Latest bodyweight</dt>
                    <dd>
                        {{ latest?.bodyweight ?? 'No reading'
                        }}<small
                            v-if="
                                latest?.bodyweight !== null &&
                                latest?.bodyweight !== undefined
                            "
                        >
                            kg</small
                        >
                    </dd>
                    <dd class="record-context">
                        {{
                            latest
                                ? displayDate(latest.check_in_date)
                                : 'Record a weigh-in in a daily check-in'
                        }}
                    </dd>
                </div>
                <div>
                    <dt>Training sessions</dt>
                    <dd>{{ workoutTotal }}</dd>
                    <dd class="record-context">
                        All sessions in the training log
                    </dd>
                </div>
                <div>
                    <dt>Daily check-ins</dt>
                    <dd>{{ checkTotal }}</dd>
                    <dd class="record-context">
                        All daily entries, including drafts
                    </dd>
                </div>
            </dl>
            <BodyweightTrend data-section="progress" :points="weightPoints" />
            <div class="section-bar" data-section="workouts">
                <h2>Recent training</h2>
                <button class="text-link" @click="emit('open', 'workouts')">
                    View workouts
                </button>
            </div>
            <div v-if="!workouts.length" class="empty-state">
                <p>
                    {{
                        canCheckIn
                            ? 'No workouts yet. Your coach’s prescribed sessions will appear here.'
                            : 'No workouts yet. Prescribe the client’s first session in Workouts.'
                    }}
                </p>
            </div>
            <article
                v-for="workout in workouts.slice(0, 3)"
                :key="workout.id"
                class="workout-summary"
            >
                <div>
                    <h3>{{ workout.workout_name }}</h3>
                    <p>
                        {{ displayDate(workout.workout_date) }} ·
                        {{ workout.workout_exercises.length }}
                        {{
                            workout.workout_exercises.length === 1
                                ? 'exercise'
                                : 'exercises'
                        }}
                    </p>
                </div>
                <span
                    class="status-pill"
                    :class="{ complete: workout.completed }"
                    >{{ workout.completed ? 'Completed' : 'Planned' }}</span
                >
            </article>
        </template>
    </section>
</template>
