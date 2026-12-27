<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import PublicPolicyLinks from '@/components/PublicPolicyLinks.vue';
import SiteHeader from '@/components/SiteHeader.vue';

defineProps<{ title: string; content: string }>();
</script>

<template>
    <Head :title="title" />
    <SiteHeader skip-target="#main-content" />
    <main
        id="main-content"
        class="account-page account-wrap legal-page"
        tabindex="-1"
    >
        <header class="legal-header">
            <Link href="/" class="text-link account-back">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M20 12H4m7 7-7-7 7-7" />
                </svg>
                Back to Stage-Ready
            </Link>
            <h1>{{ title }}</h1>
            <PublicPolicyLinks />
        </header>
        <!-- The server renders owner-supplied Markdown with raw HTML and unsafe links disabled. -->
        <article class="legal-content" v-html="content" />
    </main>
</template>
