<script setup lang="ts">
defineProps<{ expanded?: boolean }>();
</script>
<template>
    <span
        class="dropdown-indicator"
        :class="{ 'is-expanded': expanded }"
        aria-hidden="true"
    >
        <svg viewBox="0 0 20 20" fill="none">
            <path
                d="m7 5 5 5-5 5"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
                stroke-linejoin="round"
            />
        </svg>
    </span>
</template>
