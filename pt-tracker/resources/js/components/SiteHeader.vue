<script setup lang="ts">
import { Link, usePage } from '@inertiajs/vue3';
import { computed, ref, watch } from 'vue';
import BrandLockup from '@/components/BrandLockup.vue';
import { theme, toggleTheme } from '@/lib/theme';

defineProps<{ dashboard?: boolean; skipTarget?: string }>();
const page = usePage();
const account = computed(() => page.props.auth);
const themeLabel = computed(() =>
    theme.value === 'light' ? 'Switch to dark mode' : 'Switch to light mode',
);
const menuOpen = ref(false);
const trigger = ref<HTMLButtonElement>();
watch(menuOpen, (open, _, onCleanup) => {
    if (!open) return;
    function dismiss(event: PointerEvent) {
        if (
            event.target instanceof Node &&
            !trigger.value?.closest('header')?.contains(event.target)
        ) {
            menuOpen.value = false;
        }
    }
    document.addEventListener('pointerdown', dismiss);
    onCleanup(() => document.removeEventListener('pointerdown', dismiss));
});
function closeMenu() {
    if (!menuOpen.value) return;
    menuOpen.value = false;
    trigger.value?.focus();
}
function leaveHeader(event: FocusEvent) {
    if (
        event.relatedTarget instanceof Node &&
        !(event.currentTarget as HTMLElement).contains(event.relatedTarget)
    ) {
        menuOpen.value = false;
    }
}
</script>
<template>
    <header
        class="site-header"
        :class="{ 'workspace-header': dashboard }"
        @keydown.esc="closeMenu"
        @focusout="leaveHeader"
    >
        <a v-if="skipTarget" class="skip-link" :href="skipTarget"
            >Skip to main content</a
        >
        <Link
            href="/"
            class="brand"
            aria-label="Stage-Ready home"
            @click="menuOpen = false"
            ><BrandLockup
        /></Link>
        <div class="tools">
            <button
                class="theme-toggle"
                type="button"
                :aria-label="themeLabel"
                :title="themeLabel"
                @click="toggleTheme"
            >
                <svg :key="theme" viewBox="0 0 24 24" aria-hidden="true">
                    <template v-if="theme === 'dark'">
                        <circle cx="12" cy="12" r="4" />
                        <path
                            d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5"
                        />
                    </template>
                    <path
                        v-else
                        d="M20.5 13.5A8.5 8.5 0 0 1 10.5 3.5a8.5 8.5 0 1 0 10 10Z"
                    />
                </svg>
            </button>
            <button
                ref="trigger"
                class="menu-trigger"
                type="button"
                aria-controls="site-navigation"
                :aria-expanded="menuOpen"
                :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'"
                @click="menuOpen = !menuOpen"
            >
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path
                        :d="
                            menuOpen
                                ? 'M5 5l14 14M5 19L19 5'
                                : 'M2 8h20M2 16h20'
                        "
                    />
                </svg>
            </button>
        </div>
        <nav
            id="site-navigation"
            aria-label="Main navigation"
            :class="{ 'is-open': menuOpen }"
            @click="menuOpen = false"
        >
            <div v-if="!dashboard" class="sections">
                <a href="/#features">Features</a>
                <a href="/#how-it-works">How it works</a>
                <a href="/#pricing">Pricing</a>
                <a href="/#faq">FAQ</a>
            </div>
            <div class="account-nav">
                <template v-if="dashboard">
                    <span v-if="account.user" class="header-user">
                        <span class="sr-only">Signed in as </span
                        >{{ account.user.name }}
                    </span>
                    <Link
                        v-if="
                            account.user?.is_admin && page.component !== 'Admin'
                        "
                        href="/admin"
                        >Admin portal</Link
                    >
                    <slot />
                </template>
                <template v-else>
                    <Link
                        v-if="!account.user"
                        :href="account.navigation.href"
                        class="sign-in"
                        >Sign in</Link
                    >
                    <Link
                        class="join"
                        :href="
                            account.user ? account.navigation.href : '/register'
                        "
                    >
                        {{
                            account.user
                                ? account.navigation.label
                                : 'Get started'
                        }}
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <path d="M5 19 19 5M5 5h14v14" />
                        </svg>
                    </Link>
                </template>
            </div>
        </nav>
    </header>
</template>
<style scoped>
.site-header {
    position: relative;
    z-index: 30;
    display: flex;
    align-items: center;
    min-height: var(--header-height);
    padding-inline: var(--gutter);
    background: var(--ink);
    border-bottom: 1px solid var(--line);
    gap: 18px;
    font-size: 14px;
    font-weight: 500;
}
.workspace-header {
    padding-inline: clamp(20px, 3vw, 56px);
}
.skip-link {
    position: absolute;
    top: 8px;
    left: 16px;
    z-index: 100;
    padding: 12px 16px;
    color: var(--on-accent);
    background: var(--accent-fill);
    transform: translateY(-200%);
}
.skip-link:focus {
    transform: none;
}
.brand,
.tools,
.sections,
.account-nav,
nav {
    display: flex;
    align-items: center;
}
.brand {
    min-height: 44px;
}
nav {
    flex: 1;
    min-width: 0;
    justify-content: flex-end;
}
.sections {
    margin-inline: auto;
    gap: clamp(22px, 2.5vw, 46px);
}
.account-nav {
    gap: clamp(16px, 1.9vw, 32px);
}
.account-nav :deep(.text-link) {
    font-weight: 500;
    font-size: inherit;
    color: inherit;
}
nav :deep(a),
nav :deep(button) {
    display: inline-flex;
    align-items: center;
    min-height: 44px;
}
nav :deep(a:hover),
nav :deep(button:hover) {
    color: var(--accent);
}
.header-user {
    max-width: min(30vw, 30ch);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    color: var(--muted);
}
.tools {
    order: 2;
}
.join {
    padding: 0 17px;
    gap: 18px;
    border: 1px solid var(--control-line);
    border-radius: 7px;
    font-weight: 600;
}
.join:hover {
    border-color: var(--accent);
}
.site-header svg {
    width: 21px;
    height: 21px;
    fill: none;
    stroke: currentColor;
    stroke-linecap: round;
    stroke-linejoin: round;
    stroke-width: 1.7;
}
.join svg {
    width: 16px;
    height: 16px;
    transition: transform 250ms var(--motion-ease);
}
.join:hover svg {
    transform: translate(2px, -2px);
}
.tools button {
    display: grid;
    place-items: center;
    width: 44px;
    height: 44px;
    border-radius: 50%;
}
.tools button:hover {
    background: var(--raised);
    color: var(--accent);
}
.tools .menu-trigger {
    display: none;
}
.theme-toggle svg {
    animation: turn-light 440ms var(--motion-ease);
}
@keyframes turn-light {
    from {
        transform: rotate(-55deg) scale(0.7);
    }
}
@media (min-width: 941px) {
    .sections a {
        position: relative;
    }
    .sections a::after {
        content: '';
        position: absolute;
        inset: auto 0 4px;
        height: 2px;
        background: var(--accent);
        transform-origin: left;
        transform: scaleX(0);
        transition: transform 0.26s var(--motion-ease);
    }
    .sections a:is(:hover, :focus-visible)::after {
        transform: scaleX(1);
    }
}

@media (max-width: 940px) {
    .tools {
        margin-left: auto;
    }
    .tools .menu-trigger {
        display: grid;
    }
    nav {
        display: none;
        position: absolute;
        inset: 100% 0 auto;
        max-height: calc(100dvh - var(--header-height));
        overflow-y: auto;
        background: var(--surface);
        padding: 12px var(--gutter) 24px;
        border-block: 1px solid var(--line);
        box-shadow: 0 20px 32px rgb(0 0 0 / 15%);
        font-size: 17px;
    }
    nav.is-open {
        display: block;
        animation: open-nav 260ms var(--motion-ease);
    }
    @keyframes open-nav {
        from {
            opacity: 0.5;
            transform: translateY(-8px);
            clip-path: inset(0 0 35%);
        }
    }
    .sections,
    .account-nav {
        display: grid;
        gap: 4px;
    }
    .sections a {
        min-height: 52px;
        border-bottom: 1px solid var(--line);
    }
    .account-nav {
        margin-top: 8px;
    }
    .header-user {
        max-width: 100%;
    }
    .join {
        justify-content: space-between;
        padding-block: 12px;
        margin-top: 8px;
    }
}
</style>
