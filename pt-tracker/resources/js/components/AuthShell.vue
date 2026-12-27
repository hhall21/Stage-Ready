<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import SiteHeader from '@/components/SiteHeader.vue';
import { athleteImages } from '@/lib/athlete-images';

defineProps<{ title: string; heading: string; backToLogin?: boolean }>();
</script>

<template>
    <Head :title="title"><meta name="referrer" content="no-referrer" /></Head>
    <SiteHeader skip-target="#main-content" />
    <main id="main-content" class="account-page auth-layout" tabindex="-1">
        <section class="auth-content" aria-labelledby="auth-title">
            <h1 id="auth-title">{{ heading }}</h1>
            <slot />
            <Link
                v-if="backToLogin"
                href="/login"
                class="account-back text-link"
            >
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M20 12H4m7 7-7-7 7-7" />
                </svg>
                Back to sign in
            </Link>
        </section>
        <div class="auth-image" aria-hidden="true">
            <img
                :src="athleteImages.backstage"
                width="1536"
                height="1024"
                loading="lazy"
                alt=""
            />
        </div>
    </main>
</template>
