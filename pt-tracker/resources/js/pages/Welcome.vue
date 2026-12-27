<script setup lang="ts">
import { Head, Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';
import BrandLockup from '@/components/BrandLockup.vue';
import DropdownDetails from '@/components/DropdownDetails.vue';
import FeatureShowcase from '@/components/FeatureShowcase.vue';
import ProgressStory from '@/components/ProgressStory.vue';
import PublicPolicyLinks from '@/components/PublicPolicyLinks.vue';
import SiteHeader from '@/components/SiteHeader.vue';
import { useCoachPricing } from '@/composables/useCoachPricing';
import { athleteImages } from '@/lib/athlete-images';
import { vReveal } from '@/lib/motion';

const page = usePage();
const account = computed(() => page.props.auth);
const { plans } = useCoachPricing();
const description =
    'Training, nutrition, check-ins and progress in one workspace for bodybuilding and powerlifting coaches.';
const steps = [
    {
        title: 'Invite your client',
        text: 'Send an email invitation from your dashboard. Coaching starts as soon as your client accepts.',
    },
    {
        title: 'Set the plan',
        text: 'Build a training split, plan meals and set daily targets. Your client sees what to do each day.',
    },
    {
        title: 'Review the week',
        text: 'Compare the plan with completed sessions, daily check-ins and trends. Publish feedback and adjust what comes next.',
    },
];
const questions = [
    {
        title: 'How many clients can I coach?',
        text: 'Both plans include up to 20 clients. A pending invitation reserves a place until it expires or you cancel it. Ending a coaching relationship frees that place.',
    },
    {
        title: 'Do powerlifting clients need posing photos?',
        text: 'No. Posing photos and posing reviews are for bodybuilding coaches and their clients. Your coaching discipline is fixed when you register.',
    },
    {
        title: 'Can clients change the workouts I prescribe?',
        text: 'Clients log their performance against your plan. They can choose another prescribed split day or take extra rest, but cannot rewrite the workout.',
    },
    {
        title: 'Does every check-in field have to be completed?',
        text: 'No. Measurements, notes and pose photos are optional. Clients can save or submit partial check-ins. You decide what to follow up on.',
    },
    {
        title: 'What happens when I stop coaching a client?',
        text: 'If you end coaching manually, the client keeps their account, logged history, published plans and written reviews. You lose access to their records.',
    },
    {
        title: 'Can I cancel my subscription?',
        text: 'Yes. Cancel renewal in Billing and keep access through the paid period. If payment expires, coaching features pause. After seven more days without payment, Stage-Ready prepares client handovers before deleting eligible coaching records.',
    },
];
</script>

<template>
    <Head title="Bodybuilding and powerlifting coaching">
        <meta name="description" :content="description" />
        <meta
            property="og:title"
            content="Stage-Ready | Bodybuilding and powerlifting coaching"
        />
        <meta property="og:description" :content="description" />
        <meta property="og:type" content="website" />
    </Head>
    <div class="coach-home">
        <SiteHeader skip-target="#main-content" />
        <main id="main-content" tabindex="-1">
            <section class="campaign" aria-labelledby="home-title">
                <div class="campaign-photo" aria-hidden="true">
                    <img
                        :src="athleteImages.hero"
                        alt=""
                        width="1536"
                        height="1024"
                        fetchpriority="high"
                    />
                </div>
                <div class="campaign-copy">
                    <h1 id="home-title">
                        <span><span>Coach with</span></span>
                        <span
                            ><span>precision<span>.</span></span></span
                        >
                    </h1>
                    <p>
                        Plan training, manage nutrition and review check-ins in
                        one workspace for bodybuilding and powerlifting coaches.
                    </p>
                    <div class="campaign-actions">
                        <Link
                            class="button"
                            :href="
                                account.user
                                    ? account.navigation.href
                                    : '/register'
                            "
                        >
                            {{
                                account.user
                                    ? account.navigation.label
                                    : 'Start coaching'
                            }}
                            <svg viewBox="0 0 24 24" aria-hidden="true">
                                <path d="M4 12h16m-7-7 7 7-7 7" />
                            </svg>
                        </Link>
                        <a class="tour" href="#features"
                            >Explore features
                            <svg viewBox="0 0 24 24" aria-hidden="true">
                                <path d="M12 4v16m-7-7 7 7 7-7" />
                            </svg>
                        </a>
                    </div>
                </div>
                <ProgressStory class="hero-progress" />
            </section>
            <FeatureShowcase />
            <section
                id="how-it-works"
                class="workflow home-section"
                aria-labelledby="workflow-title"
            >
                <div class="backstage" v-reveal>
                    <img
                        :src="athleteImages.backstage"
                        alt=""
                        width="1536"
                        height="1024"
                        loading="lazy"
                        decoding="async"
                    />
                </div>
                <div class="workflow-guide">
                    <h2 id="workflow-title" v-reveal>
                        How it works<span>.</span>
                    </h2>
                    <ol>
                        <li
                            v-for="(step, i) in steps"
                            :key="step.title"
                            v-reveal
                            :style="{ '--reveal-delay': i * 0.08 + 's' }"
                        >
                            <span aria-hidden="true">0{{ i + 1 }}</span>
                            <h3>{{ step.title }}</h3>
                            <p>{{ step.text }}</p>
                        </li>
                    </ol>
                </div>
            </section>
            <section
                id="pricing"
                class="pricing home-section"
                aria-labelledby="price-title"
            >
                <div class="plan-intro" v-reveal>
                    <h2 id="price-title">Coach plans<span>.</span></h2>
                    <p>
                        Each plan covers up to
                        {{ plans.bodybuilding.client_limit }} clients. Prices
                        are in GBP. Plans renew automatically each month. Cancel
                        renewal from Billing.
                    </p>
                </div>
                <div class="plans" v-reveal>
                    <Link
                        v-for="plan in [plans.powerlifting, plans.bodybuilding]"
                        :key="plan.discipline"
                        :href="
                            account.user
                                ? account.navigation.href
                                : '/register?discipline=' + plan.discipline
                        "
                        class="plan"
                    >
                        <div class="trophy">
                            <img
                                :src="athleteImages.trophies[plan.discipline]"
                                width="1536"
                                height="1024"
                                alt=""
                                loading="lazy"
                                decoding="async"
                            />
                        </div>
                        <div>
                            <h3>{{ plan.label }}</h3>
                            <p>
                                {{
                                    plan.discipline === 'bodybuilding'
                                        ? 'Includes posing reviews and competition prep.'
                                        : 'Training, nutrition, check-ins and progress tracking.'
                                }}
                            </p>
                        </div>
                        <span class="price"
                            >{{ plan.price_label }}<small> / month</small></span
                        >
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <path d="M5 19 19 5M5 5h14v14" />
                        </svg>
                    </Link>
                </div>
            </section>
            <section
                id="faq"
                class="questions home-section two-col"
                aria-labelledby="questions-title"
            >
                <h2 id="questions-title" v-reveal>
                    Common questions<span>.</span>
                </h2>
                <div class="question-list">
                    <DropdownDetails
                        v-for="question in questions"
                        :key="question.title"
                        content-class="faq-answer"
                    >
                        <template #summary>{{ question.title }}</template>
                        <p>{{ question.text }}</p>
                    </DropdownDetails>
                </div>
            </section>
        </main>
        <footer>
            <Link href="/" aria-label="Stage-Ready home"><BrandLockup /></Link>
            <PublicPolicyLinks />
            <a class="tour" href="#main-content"
                >Back to top
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M12 20V4M5 11l7-7 7 7" />
                </svg>
            </a>
        </footer>
    </div>
</template>
<style scoped>
.coach-home :deep(.site-header) {
    position: sticky;
    top: 0;
}
.coach-home :is(section[id], main) {
    scroll-margin-top: var(--header-height);
}
.campaign {
    position: relative;
    isolation: isolate;
    display: flex;
    align-items: center;
    min-height: clamp(620px, calc(94svh - var(--header-height)), 980px);
    padding: clamp(60px, 7vw, 140px) var(--gutter);
    overflow: clip;
}
.campaign-photo {
    position: absolute;
    z-index: -1;
    inset: 0 0 0 21%;
    mask-image: linear-gradient(90deg, transparent, #000 45%);
    animation: open-frame 1050ms var(--motion-ease);
}
.campaign-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: 50% 17%;
    animation: settle 1450ms var(--motion-ease);
}
.campaign-photo::after {
    position: absolute;
    content: '';
    inset: 0;
    background:
        linear-gradient(90deg, var(--ink), transparent 48%),
        linear-gradient(
            0deg,
            var(--ink) 0%,
            transparent 21%,
            transparent 90%,
            rgb(8 10 13 / 40%)
        );
}
[data-theme='light'] .campaign-photo {
    mask-image: linear-gradient(90deg, transparent 4%, #000 52%);
}
[data-theme='light'] .campaign-photo::after {
    background:
        linear-gradient(90deg, var(--ink) 4%, transparent 55%),
        linear-gradient(0deg, var(--ink), transparent 20%);
}
.campaign-copy {
    position: relative;
    max-width: 57%;
}
h1,
h2 {
    margin: 0;
    font-family: var(--font-display);
    font-weight: 800;
    text-transform: uppercase;
}
h1 {
    font-size: clamp(84px, min(11.4vw, 20vh), 216px);
    line-height: 0.79;
    letter-spacing: -0.027em;
    word-spacing: -0.18em;
}
h1 > span {
    display: block;
    overflow: clip;
    padding-block: 0.07em;
    margin-block: -0.07em;
    white-space: nowrap;
}
h1 > span > span {
    display: block;
    animation: lift-type 780ms var(--motion-ease) both;
}
h1 > span + span > span {
    animation-delay: 100ms;
}
h1 > span:last-child > span > span,
h2 span {
    color: var(--accent);
}
.campaign-copy p {
    max-width: min(43ch, 90%);
    margin: clamp(26px, 2.6vw, 44px) 0 0;
    color: color-mix(in srgb, var(--text) 82%, var(--ink));
    font-size: clamp(17px, 1.35vw, 22px);
    line-height: 1.55;
    text-wrap: pretty;
}
.campaign-actions {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 14px clamp(24px, 2.4vw, 48px);
    margin-top: clamp(26px, 2.6vw, 44px);
}
.campaign-actions .button {
    min-height: 56px;
    padding-inline: 25px;
    gap: 28px;
    font-size: 16px;
}
.campaign-actions svg,
.plan svg,
.tour svg {
    width: 20px;
    height: 20px;
    fill: none;
    stroke: currentColor;
    stroke-width: 1.8;
    stroke-linecap: round;
    stroke-linejoin: round;
    transition: transform 0.3s var(--motion-ease);
}
.campaign-actions .button:hover svg {
    transform: translateX(4px);
}
.tour {
    min-height: 44px;
    display: inline-flex;
    align-items: center;
    gap: 12px;
    font-size: 15px;
    font-weight: 600;
}
.tour svg {
    width: 18px;
    height: 18px;
}
.tour:hover {
    color: var(--accent);
}
.campaign .tour:hover svg {
    transform: translateY(4px);
}
.hero-progress {
    position: absolute;
    bottom: 9%;
    right: var(--gutter);
    animation: float-in 0.95s 0.28s var(--motion-ease) both;
}
.home-section,
footer {
    border-top: 1px solid var(--line);
    padding: clamp(70px, 7.5vw, 152px) var(--gutter);
}
h2 {
    font-size: clamp(54px, 5.65vw, 106px);
    line-height: 0.88;
    letter-spacing: -0.027em;
    word-spacing: -0.16em;
    text-wrap: balance;
}
h3 {
    margin: 0;
    font-size: clamp(22px, 2vw, 35px);
    font-weight: 600;
    line-height: 1.2;
    letter-spacing: -0.035em;
}
.home-section p {
    max-width: 48ch;
    font-size: clamp(16px, 1.17vw, 19px);
    line-height: 1.65;
    color: var(--muted);
    margin: 16px 0 0;
}
.workflow {
    display: grid;
    grid-template-columns: minmax(0, 1.18fr) minmax(0, 1fr);
    align-items: center;
    gap: 4vw;
    position: relative;
    padding-left: 0;
    overflow: clip;
}
.backstage {
    position: absolute;
    inset: 0 46% 0 0;
    overflow: clip;
    mask-image: linear-gradient(90deg, black 73%, transparent);
}
.backstage img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: 49% 25%;
    mask-image: linear-gradient(
        0deg,
        transparent,
        black 15%,
        black 93%,
        transparent
    );
}
.workflow-guide {
    grid-column: 2;
}
[data-theme='light'] .backstage,
[data-theme='light'] .backstage img {
    mask-image: none;
}
@media (min-width: 781px) {
    [data-theme='light'] .backstage {
        right: 51%;
    }
}
.workflow ol {
    display: grid;
    gap: clamp(20px, 2vw, 40px);
    list-style: none;
    padding: 0;
    margin: clamp(32px, 3.6vw, 66px) 0 0;
}
.workflow li {
    display: grid;
    grid-template-columns: auto 1fr;
    column-gap: clamp(16px, 2vw, 36px);
    align-items: baseline;
    border-top: 1px solid var(--line);
    padding-top: 20px;
}
.workflow li span {
    font: 680 clamp(26px, 2.5vw, 44px)/1 var(--font-display);
    color: var(--accent);
    min-width: 1.1em;
}
.workflow li p {
    grid-column: 2;
    margin-top: 8px;
}
.two-col {
    display: grid;
    grid-template-columns: minmax(0, 0.75fr) minmax(0, 1.35fr);
    gap: 7vw;
}
.pricing {
    background: var(--surface);
}
.plan-intro,
.plans {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: clamp(28px, 5vw, 94px);
}
.plan-intro {
    align-items: center;
    margin-bottom: clamp(32px, 4vw, 72px);
}
.plan-intro p {
    margin: 0;
    max-width: 52ch;
}
.plan {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto auto;
    grid-template-rows: auto 1fr;
    align-items: center;
    gap: 20px clamp(12px, 1.6vw, 28px);
    padding-bottom: 24px;
    border-bottom: 1px solid var(--control-line);
}
.trophy {
    display: grid;
    place-items: center;
    grid-column: 1/-1;
    overflow: clip;
    background: #03060b;
    padding-block: clamp(12px, 1.25vw, 24px);
    mask-image:
        linear-gradient(90deg, transparent, black 26%, black 74%, transparent),
        linear-gradient(0deg, transparent, black 14%, black 92%, transparent);
    mask-composite: intersect;
}
[data-theme='light'] .trophy {
    mask-image: none;
    border-radius: 12px;
}
.trophy img {
    width: min(100%, clamp(345px, 33vw, 630px));
    height: auto;
    mask-image:
        linear-gradient(90deg, transparent, black 15%, black 85%, transparent),
        linear-gradient(0deg, transparent, black 6%, black 98%, transparent);
    mask-composite: intersect;
    transition:
        transform 0.6s var(--motion-ease),
        filter 0.6s var(--motion-ease);
}
.plan:is(:hover, :focus-visible) {
    color: var(--accent);
    border-color: currentColor;
}
.plan:is(:hover, :focus-visible) img {
    transform: scale(1.045);
    filter: brightness(1.12);
}
.plan svg {
    width: 26px;
    height: 26px;
    color: var(--accent);
}
.plan:is(:hover, :focus-visible) svg {
    transform: translate(3px, -3px);
}
.plan p {
    font-size: 15px;
    line-height: 1.5;
    margin: 6px 0 0;
}
.price {
    font-size: 36px;
    font-weight: 600;
    letter-spacing: -0.04em;
    white-space: nowrap;
}
.price small {
    font-size: 14px;
    letter-spacing: 0;
    font-weight: 500;
    color: var(--muted);
}
.question-list details {
    border-top: 1px solid var(--line);
}
.question-list details:last-child {
    border-bottom: 1px solid var(--line);
}
.question-list :deep(.dropdown-summary) {
    flex-direction: row-reverse;
    justify-content: space-between;
    align-items: center;
    font-size: clamp(17px, 1.45vw, 22px);
    padding: 22px 0;
    line-height: 1.4;
    font-weight: 500;
    letter-spacing: -0.018em;
}
.question-list :deep(.dropdown-summary:hover) {
    color: var(--accent);
}
.question-list :deep(.faq-answer) {
    padding: 0 24px 24px 0;
}
.question-list p {
    max-width: 65ch;
    margin: 0;
}
footer {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 18px 30px;
    padding-block: 38px;
}
@keyframes lift-type {
    from {
        transform: translateY(108%);
    }
    to {
        transform: none;
    }
}
@keyframes settle {
    from {
        transform: scale(1.065);
    }
    to {
        transform: scale(1);
    }
}
@keyframes open-frame {
    from {
        clip-path: polygon(82% 0, 100% 0, 100% 100%, 53% 100%);
    }
    to {
        clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
    }
}
@keyframes float-in {
    from {
        transform: translateY(22px);
        opacity: 0;
    }
    to {
        transform: none;
        opacity: 1;
    }
}
@supports (animation-timeline: view()) {
    @media (prefers-reduced-motion: no-preference) {
        .campaign {
            view-timeline-name: --cover;
        }
        .campaign-photo img {
            animation:
                settle 1450ms var(--motion-ease),
                drift linear both;
            animation-timeline: auto, --cover;
            animation-range:
                normal,
                exit 0% exit 100%;
        }
        .backstage {
            view-timeline-name: --stage;
        }
        .backstage img {
            animation: curtain-light linear both;
            animation-timeline: --stage;
            animation-range: entry 0% cover 60%;
            transform-origin: 40% 32%;
        }
        @keyframes curtain-light {
            from {
                transform: scale(1.07);
                filter: brightness(0.58);
            }
            to {
                transform: none;
                filter: brightness(1);
            }
        }
        @keyframes drift {
            to {
                translate: 0 14%;
            }
        }
    }
}
@media (max-width: 1040px) {
    .campaign {
        min-height: clamp(560px, 78svh, 780px);
    }
    .campaign-copy {
        max-width: 57%;
    }
    .campaign-copy p {
        max-width: 37ch;
    }
    .campaign-photo {
        left: 16%;
    }
    .campaign .campaign-photo::after {
        background:
            linear-gradient(
                90deg,
                var(--ink) 7%,
                color-mix(in srgb, var(--ink) 62%, transparent) 41%,
                transparent 67%
            ),
            linear-gradient(0deg, var(--ink), transparent 22%);
    }
    .hero-progress {
        bottom: 7%;
    }
    .two-col {
        gap: 5vw;
    }
    .price small {
        display: block;
    }
    .plan p {
        font-size: 14px;
    }
}
@media (max-width: 780px) {
    .campaign {
        display: flex;
        flex-direction: column;
        align-items: stretch;
        justify-content: flex-end;
        min-height: 0;
        padding-top: clamp(235px, 68vw, 430px);
        padding-bottom: 48px;
    }
    .campaign-photo {
        inset: 0 0 auto;
        height: clamp(345px, 100vw, 595px);
    }
    .campaign .campaign-photo {
        mask-image: linear-gradient(0deg, transparent 0%, #000 48%);
    }
    .campaign .campaign-photo::after {
        background: linear-gradient(0deg, var(--ink), transparent 50%);
    }
    .campaign-photo img {
        object-position: center 20%;
    }
    .campaign-copy {
        max-width: none;
    }
    h1 {
        font-size: clamp(72px, 16.8vw, 112px);
        line-height: 0.8;
    }
    .campaign-copy p {
        font-size: 17px;
        max-width: 43ch;
        margin-top: 24px;
    }
    .campaign-actions {
        margin-top: 24px;
        gap: 10px 22px;
    }
    .campaign-actions .button {
        font-size: 15px;
        gap: 18px;
        padding-inline: 18px;
        min-height: 50px;
    }
    .tour {
        font-size: 14px;
        gap: 8px;
    }
    .campaign .hero-progress {
        position: relative;
        inset: auto;
        margin-top: 32px;
        width: min(100%, 415px);
        background: var(--surface);
        border-color: var(--line);
    }
    .home-section {
        padding-block: 56px;
    }
    h2 {
        font-size: clamp(46px, 11vw, 76px);
    }
    .two-col,
    .plan-intro,
    .plans {
        grid-template-columns: 1fr;
        gap: 32px;
    }
    .workflow {
        display: block;
        padding-top: 0;
    }
    .backstage {
        position: relative;
        inset: auto;
        margin-right: calc(-1 * var(--gutter));
        mask-image: linear-gradient(0deg, transparent, black 22%);
    }
    .backstage img {
        height: auto;
        mask-image: none;
    }
    .workflow-guide {
        position: relative;
        margin-top: -4vw;
        padding-left: var(--gutter);
    }
    [data-theme='light'] .workflow-guide {
        margin-top: 32px;
    }
    .plan-intro {
        gap: 18px;
    }
    .plan {
        gap: 16px 12px;
        padding-bottom: 20px;
    }
    .trophy img {
        width: min(100%, 480px);
    }
    .plan svg {
        width: 19px;
        height: 19px;
    }
    .price {
        font-size: 30px;
    }
    .price small {
        font-size: 12px;
    }
    footer {
        padding-block: 26px;
    }
    footer :deep(.policy-links) {
        order: 1;
        flex-basis: 100%;
    }
}
@media (max-width: 400px) {
    .campaign-actions {
        gap: 10px 16px;
    }
    .campaign-actions .button {
        padding-inline: 14px;
        gap: 12px;
    }
    .plan {
        gap: 14px 10px;
    }
    .plan h3 {
        font-size: 20px;
    }
    .plan p {
        font-size: 14px;
    }
}
</style>
