<script setup lang="ts">
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { computed, onMounted, ref } from 'vue';
import DropdownDetails from '@/components/DropdownDetails.vue';
import PublicPolicyLinks from '@/components/PublicPolicyLinks.vue';
import SiteHeader from '@/components/SiteHeader.vue';
import { useCoachPricing } from '@/composables/useCoachPricing';
import { api, message } from '@/lib/tracker-api';
import type { CoachPlan } from '@/types/billing';

const page = usePage();
const account = computed(() => page.props.auth.user);
const navigation = computed(() => page.props.auth.navigation);
const backHref = computed(() => navigation.value.workspace_url ?? '/');
const backLabel = computed(() =>
    navigation.value.workspace_url
        ? account.value?.is_admin
            ? 'Back to admin portal'
            : 'Back to workspace'
        : 'Back to Stage-Ready',
);
type Billing = CoachPlan & {
    has_access: boolean;
    exempt: boolean;
    payments_configured: boolean;
    subscription_management_configured: boolean;
    status: string;
    last_paid_at: string | null;
    paid_through: string | null;
    retention_expires_at: string | null;
    data_purged_at: string | null;
    cancel_at_period_end: boolean;
    can_manage_subscription: boolean;
    has_subscription: boolean;
};
const billing = ref<Billing | null>(null);
const { plans, coachPlan } = useCoachPricing();
const plan = computed(() => billing.value ?? coachPlan.value);
const busy = ref(false);
const error = ref('');
const notice = ref('');
const isCoach = computed(() => account.value?.role === 'coach');
const subscriptionEnded = computed(() =>
    ['canceled', 'incomplete_expired'].includes(billing.value?.status ?? ''),
);
function timestamp(value: string) {
    return new Intl.DateTimeFormat('en-GB', {
        dateStyle: 'medium',
        timeStyle: 'short',
    }).format(new Date(value));
}

const features = computed(() => [
    {
        title: `Up to ${plan.value?.client_limit ?? plans.value.powerlifting.client_limit} active clients`,
        description:
            'Keep each client’s plans, progress and feedback together.',
    },
    {
        title: 'Training plans',
        description:
            'Prescribed sessions, workout logs and progress in one place.',
    },
    {
        title: 'Nutrition and daily practice',
        description:
            plan.value?.discipline === 'powerlifting'
                ? 'Meal plans and daily cardio targets.'
                : 'Meal plans and cardio, with posing and vacuum practice for bodybuilding.',
    },
    {
        title: 'Check-ins',
        description:
            plan.value?.discipline === 'powerlifting'
                ? 'Daily readings and bodyweight trends.'
                : 'Daily readings and bodyweight trends, plus optional bodybuilding photos.',
    },
    {
        title: 'Coach reviews',
        description: 'Review progress and adjust each client’s plan.',
    },
]);

async function refreshBilling() {
    billing.value = (await api<{ data: Billing }>('/api/billing')).data;
}
async function checkout() {
    busy.value = true;
    error.value = '';
    try {
        const result = await api<{ url: string }>(
            '/api/billing/checkout',
            'POST',
        );
        window.location.assign(result.url);
    } catch (cause) {
        error.value = message(cause);
        busy.value = false;
    }
}
async function manageBilling() {
    busy.value = true;
    error.value = '';
    try {
        const result = await api<{ url: string }>(
            '/api/billing/portal',
            'POST',
        );
        window.location.assign(result.url);
    } catch (cause) {
        error.value = message(cause);
        busy.value = false;
    }
}
onMounted(async () => {
    if (!isCoach.value) return;
    busy.value = true;
    try {
        await refreshBilling();
        const session = new URLSearchParams(window.location.search).get(
            'session_id',
        );
        if (session) {
            billing.value = (
                await api<{ data: Billing }>('/api/billing/confirm', 'POST', {
                    session_id: session,
                })
            ).data;
            notice.value = billing.value.has_access
                ? 'Payment confirmed. Your coach workspace is ready.'
                : 'Payment is still being confirmed. Refresh this page to check again.';
        }
        if (
            billing.value?.has_access !==
            Boolean(navigation.value.workspace_url)
        ) {
            router.reload({ only: ['auth'] });
        }
    } catch (cause) {
        error.value = message(cause);
    } finally {
        busy.value = false;
    }
});
</script>

<template>
    <Head title="Payment">
        <meta name="robots" content="noindex, nofollow" />
        <meta
            name="description"
            :content="`Subscribe to Stage-Ready: powerlifting ${plans.powerlifting.price_label}/month or bodybuilding ${plans.bodybuilding.price_label}/month through Stripe Checkout.`"
        />
    </Head>
    <SiteHeader skip-target="#main-content" />
    <main
        id="main-content"
        class="account-page account-wrap payment-page"
        tabindex="-1"
    >
        <Link :href="backHref" class="account-back text-link">
            <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M20 12H4m7 7-7-7 7-7" />
            </svg>
            {{ backLabel }}
        </Link>
        <header class="payment-heading">
            <h1>
                {{ account && isCoach ? 'Coach billing' : 'Coach membership' }}
            </h1>
            <p v-if="account" class="billing-identity">
                <strong>{{ account.name }}</strong> {{ account.email }}
            </p>
            <p v-else>
                Create a coach account, verify your email and pay securely
                through Stripe.
            </p>
        </header>
        <p v-if="error" class="notice" role="alert">{{ error }}</p>
        <p v-if="notice" class="notice" role="status">{{ notice }}</p>
        <div class="billing-layout payment-layout">
            <aside
                class="billing-summary payment-summary"
                aria-labelledby="summary-title"
            >
                <h2 id="summary-title">Payment summary</h2>
                <dl class="payment-line-items">
                    <div v-if="plan">
                        <dt>Plan</dt>
                        <dd>{{ plan.label }}</dd>
                    </div>
                    <div v-if="plan">
                        <dt>Billing period</dt>
                        <dd>Every month</dd>
                    </div>
                    <template v-if="!plan">
                        <div v-for="option in plans" :key="option.discipline">
                            <dt>{{ option.label }}</dt>
                            <dd>{{ option.price_label }} GBP / month</dd>
                        </div>
                    </template>
                </dl>

                <div class="billing-price">
                    <span v-if="!plan">From</span>
                    <strong>{{
                        plan?.price_label ?? plans.powerlifting.price_label
                    }}</strong>
                    <span>GBP / month</span>
                </div>
                <p v-if="subscriptionEnded" class="form-help">
                    This subscription has ended and will not renew.
                </p>
                <p
                    v-else-if="
                        !billing?.exempt &&
                        !billing?.cancel_at_period_end &&
                        (!isCoach || billing)
                    "
                    class="form-help"
                >
                    Renews automatically each month. Cancel through billing.
                </p>
                <p v-if="isCoach && busy && !billing" role="status">
                    Checking your subscription…
                </p>
                <Link
                    v-if="!account"
                    href="/register"
                    class="button payment-continue"
                    >Create coach account</Link
                >
                <Link
                    v-else-if="!isCoach"
                    href="/dashboard"
                    class="button payment-continue"
                    >Open your client workspace</Link
                >
                <Link
                    v-else-if="!account.email_verified_at && !billing?.exempt"
                    href="/email/verify"
                    class="button payment-continue"
                    >Verify your email to continue</Link
                >
                <button
                    v-else-if="
                        billing && !billing.exempt && !billing.has_access
                    "
                    type="button"
                    class="button payment-continue"
                    :disabled="busy || !billing.payments_configured"
                    @click="checkout"
                >
                    {{
                        busy
                            ? 'Please wait…'
                            : billing.can_manage_subscription
                              ? 'Restore paid access'
                              : `Subscribe for ${billing.price_label} / month`
                    }}
                </button>
                <Link
                    v-if="billing?.has_access"
                    :href="navigation.workspace_url ?? '/dashboard'"
                    class="button payment-continue"
                    >{{
                        account?.is_admin
                            ? 'Open admin portal'
                            : 'Open coach workspace'
                    }}</Link
                >
                <button
                    v-if="billing?.can_manage_subscription"
                    type="button"
                    class="text-link"
                    :disabled="
                        busy || !billing.subscription_management_configured
                    "
                    @click="manageBilling"
                >
                    Manage payments
                </button>
                <Link
                    v-if="billing?.has_subscription && !subscriptionEnded"
                    href="/subscription/cancel"
                    class="text-link payment-cancel-link"
                    >{{
                        billing.cancel_at_period_end
                            ? 'View cancellation'
                            : 'Cancel subscription'
                    }}</Link
                >
                <p
                    v-if="
                        billing &&
                        !billing.payments_configured &&
                        !billing.exempt
                    "
                    class="notice"
                    role="status"
                >
                    Payments are not available yet. Your account is saved.
                    Please return when checkout is configured.
                </p>
                <div
                    v-if="
                        billing &&
                        (billing.exempt ||
                            billing.last_paid_at ||
                            billing.paid_through ||
                            billing.cancel_at_period_end ||
                            billing.retention_expires_at ||
                            billing.data_purged_at)
                    "
                    class="payment-history"
                >
                    <p v-if="billing.exempt">
                        Your administrator or development account already has
                        access.
                    </p>
                    <p v-if="billing.last_paid_at">
                        Last payment: {{ timestamp(billing.last_paid_at) }}
                    </p>
                    <p v-if="billing.paid_through">
                        Paid access ends: {{ timestamp(billing.paid_through) }}
                    </p>
                    <p
                        v-if="
                            billing.cancel_at_period_end && !subscriptionEnded
                        "
                    >
                        Cancellation is scheduled for the end of your paid
                        period.
                    </p>
                    <p
                        v-if="
                            !billing.has_access &&
                            billing.retention_expires_at &&
                            !billing.data_purged_at
                        "
                    >
                        Coaching data is retained until
                        {{ timestamp(billing.retention_expires_at) }}. Restore
                        payment before then to keep it.
                    </p>
                    <p v-if="billing.data_purged_at">
                        The retention period ended and eligible coaching data
                        was removed. A new payment starts access again. Deleted
                        records cannot be restored.
                    </p>
                </div>

                <div
                    v-if="!billing?.exempt && !billing?.has_access"
                    class="payment-provider"
                >
                    <span class="payment-lock" aria-hidden="true">
                        <svg viewBox="0 0 24 24" fill="none">
                            <rect
                                x="5"
                                y="10"
                                width="14"
                                height="11"
                                rx="2"
                                stroke="currentColor"
                                stroke-width="1.5"
                            />
                            <path
                                d="M8 10V7a4 4 0 0 1 8 0v3m-4 5v2"
                                stroke="currentColor"
                                stroke-width="1.5"
                                stroke-linecap="round"
                            />
                        </svg>
                    </span>

                    <p>
                        Choose your payment method and review the total on
                        Stripe Checkout.
                    </p>
                </div>
            </aside>
            <div class="payment-overview">
                <section class="payment-plan" aria-labelledby="plan-title">
                    <h2 id="plan-title">What’s included</h2>
                    <ul class="payment-features">
                        <li
                            v-for="(feature, index) in features"
                            :key="feature.title"
                            :style="{ '--check-delay': index * 45 + 'ms' }"
                        >
                            <span
                                class="payment-feature-check"
                                aria-hidden="true"
                            >
                                <svg viewBox="0 0 24 24" fill="none">
                                    <path
                                        d="m6 12 4 4 8-8"
                                        pathLength="1"
                                        stroke="currentColor"
                                        stroke-width="1.6"
                                        stroke-linecap="round"
                                        stroke-linejoin="round"
                                    />
                                </svg>
                            </span>
                            <div>
                                <h3>{{ feature.title }}</h3>
                                <p>{{ feature.description }}</p>
                            </div>
                        </li>
                    </ul>
                </section>
                <section
                    class="payment-questions"
                    aria-labelledby="questions-title"
                >
                    <h2 id="questions-title">Billing and access</h2>
                    <DropdownDetails>
                        <template #summary
                            >Where do I enter my payment details?</template
                        >
                        <p>
                            Enter your payment details on Stripe Checkout.
                            Review the final amount before confirming your
                            payment.
                        </p>
                    </DropdownDetails>
                    <DropdownDetails>
                        <template #summary
                            >How does monthly access work?</template
                        >
                        <p>
                            Powerlifting membership costs
                            {{ plans.powerlifting.price_label }} GBP per month.
                            Bodybuilding membership costs
                            {{ plans.bodybuilding.price_label }} GBP per month.
                            Both renew automatically. Cancel in your billing
                            settings. Access continues until the paid period
                            ends.
                        </p>
                    </DropdownDetails>

                    <DropdownDetails>
                        <template #summary
                            >What happens when paid access ends?</template
                        >
                        <p>
                            Coach and client features pause. Coaching data is
                            kept for seven extra days. If still unpaid, eligible
                            records are deleted after client handovers are
                            prepared. Clients must save their handover when
                            opening it. It is then removed from their account.
                        </p>
                    </DropdownDetails>
                    <PublicPolicyLinks />
                </section>
            </div>
        </div>
    </main>
</template>
