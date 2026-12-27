<script setup lang="ts">
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { computed, ref } from 'vue';
import PublicPolicyLinks from '@/components/PublicPolicyLinks.vue';
import SiteHeader from '@/components/SiteHeader.vue';
import { useCoachPricing } from '@/composables/useCoachPricing';
import { api, message } from '@/lib/tracker-api';

const page = usePage();
const navigation = computed(() => page.props.auth.navigation);
const name = ref('');
const email = ref('');
const password = ref('');
const confirmation = ref('');
const selection = new URLSearchParams(page.url.split('?')[1]?.split('#')[0]);
const discipline = ref<'bodybuilding' | 'powerlifting'>(
    selection.get('discipline') === 'powerlifting'
        ? 'powerlifting'
        : 'bodybuilding',
);
const { plans } = useCoachPricing();
const plan = computed(() => plans.value[discipline.value]);
const busy = ref(false);
const error = ref('');
async function register() {
    busy.value = true;
    error.value = '';
    try {
        await api('/api/register', 'POST', {
            name: name.value,
            email: email.value,
            password: password.value,
            password_confirmation: confirmation.value,
            is_bodybuilding_coach: discipline.value === 'bodybuilding',
        });
        password.value = '';
        confirmation.value = '';
        router.visit('/email/verify');
    } catch (cause) {
        error.value = message(cause);
    } finally {
        busy.value = false;
    }
}
</script>
<template>
    <Head title="Create your coach account" />
    <SiteHeader skip-target="#main-content" />
    <main
        id="main-content"
        class="account-page account-wrap register-page"
        tabindex="-1"
    >
        <div
            v-if="page.props.auth.user"
            class="signed-in-card"
            aria-labelledby="signed-in-title"
        >
            <div class="signed-in-heading">
                <h1 id="signed-in-title">
                    {{
                        navigation.workspace_url
                            ? 'Welcome back'
                            : 'Finish your account setup'
                    }}
                </h1>
                <p
                    v-if="navigation.workspace_url"
                    class="signed-in-description"
                >
                    Your Stage-Ready account is ready. Pick up where you left
                    off in your workspace.
                </p>
                <p
                    v-else-if="!page.props.auth.user.email_verified_at"
                    class="signed-in-description"
                >
                    Verify your email, then subscribe to unlock your coaching
                    workspace.
                </p>
                <p v-else class="signed-in-description">
                    Your email is verified. Subscribe to unlock your coaching
                    workspace.
                </p>
            </div>
            <div class="signed-in-account">
                <span class="signed-in-avatar" aria-hidden="true">{{
                    page.props.auth.user.name.trim().charAt(0).toUpperCase()
                }}</span>
                <div>
                    <p class="signed-in-name">
                        {{ page.props.auth.user.name }}
                    </p>
                    <p class="signed-in-email">
                        {{ page.props.auth.user.email }}
                    </p>
                </div>
            </div>
            <div class="signed-in-actions">
                <Link :href="navigation.href" class="button signed-in-primary">
                    {{ navigation.label }}
                    <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                        <path d="M5 12h14m-6-6 6 6-6 6" />
                    </svg>
                </Link>
                <Link
                    v-if="
                        page.props.auth.user.role === 'coach' &&
                        navigation.workspace_url &&
                        page.props.auth.user.email_verified_at
                    "
                    href="/payment"
                    class="button button-secondary"
                    >Manage coach billing</Link
                >
            </div>
        </div>

        <form v-else class="register-form" @submit.prevent="register">
            <section class="register-intro" aria-labelledby="register-title">
                <h1 id="register-title">Create your coach account</h1>
                <p>
                    Coach up to {{ plan.client_limit }} clients. No invitation
                    or approval needed.
                </p>
                <fieldset
                    class="register-plans"
                    aria-describedby="discipline-help"
                >
                    <legend>Coaching discipline</legend>
                    <div class="register-options">
                        <label
                            v-for="option in [
                                plans.bodybuilding,
                                plans.powerlifting,
                            ]"
                            :key="option.discipline"
                            class="register-option"
                        >
                            <input
                                v-model="discipline"
                                type="radio"
                                name="discipline"
                                :value="option.discipline"
                                required
                            />
                            <span>{{ option.label }}</span>
                            <span class="register-price"
                                ><strong>{{ option.price_label }}</strong> /
                                month</span
                            >
                        </label>
                    </div>
                    <p id="discipline-help" class="form-help">
                        Your discipline is fixed when you create your account.
                        Bodybuilding includes private posing photos and reviews.
                    </p>
                </fieldset>
            </section>
            <section
                class="account-fields registration-fields"
                aria-label="Coach account details"
            >
                <h2>Account details</h2>
                <p v-if="error" class="notice" role="alert">{{ error }}</p>
                <label
                    >Full name<input
                        v-model="name"
                        name="name"
                        autocomplete="name"
                        maxlength="100"
                        required
                /></label>
                <label
                    >Email address<input
                        v-model="email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        placeholder="you@example.com"
                        maxlength="255"
                        required
                /></label>
                <label
                    >Password<input
                        v-model="password"
                        name="password"
                        type="password"
                        autocomplete="new-password"
                        minlength="12"
                        maxlength="72"
                        required
                        aria-describedby="password-help"
                /></label>
                <p id="password-help" class="form-help">
                    Use at least 12 characters, with uppercase and lowercase
                    letters and a number. Maximum 72 bytes.
                </p>
                <label
                    >Confirm password<input
                        v-model="confirmation"
                        name="password_confirmation"
                        type="password"
                        autocomplete="new-password"
                        minlength="12"
                        maxlength="72"
                        required
                /></label>

                <p class="register-next" aria-live="polite">
                    Next, verify your email and subscribe through Stripe for
                    <strong :key="plan.discipline"
                        >{{ plan.price_label }} per month</strong
                    >. Your subscription renews automatically each month.
                </p>
                <button class="button" :disabled="busy">
                    {{ busy ? 'Creating account…' : 'Create coach account' }}
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                        <path d="M4 12h16m-7-7 7 7-7 7" />
                    </svg>
                </button>
                <p class="form-help">
                    Already a member?
                    <Link href="/login" class="text-link">Sign in</Link>.
                    Clients join through an invitation from their coach.
                </p>
            </section>
            <div class="register-terms">
                <h2>Billing and cancellation</h2>
                <p class="form-help">
                    Cancel renewal on your billing page. Coaching access pauses
                    when the paid period ends. Data is kept for seven extra
                    days. If still unpaid, eligible coaching records are deleted
                    after client handovers are prepared. Billing-expiry
                    handovers are removed after clients open them.
                </p>
                <PublicPolicyLinks />
            </div>
        </form>
    </main>
</template>
