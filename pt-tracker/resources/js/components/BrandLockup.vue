<template>
    <span class="wordmark">
        <svg aria-hidden="true" viewBox="0 0 65 36" fill="currentColor">
            <path
                d="M11 2h24l-3 7H15l-1.6 4H30L22 34H0l2.9-7H17l2.4-6H2.8L11 2Z"
            />
            <path
                fill="var(--accent)"
                fill-rule="evenodd"
                d="M38 2H65l-8 19h-7l6 13H45l-5-13h-1l-5 13h-9L38 2Zm6 7-2 5h9l2-5h-9Z"
            />
        </svg>
        Stage-Ready
    </span>
</template>
<style scoped>
.wordmark {
    display: inline-flex;
    gap: 0.37em;
    align-items: center;
    text-transform: uppercase;
    font-family: var(--font-display);
    font-size: 29px;
    letter-spacing: -0.025em;
    font-weight: 820;
    line-height: 1;
    white-space: nowrap;
}
.wordmark svg {
    width: 1.54em;
    height: auto;
    margin-top: 0.05em;
}
@media (max-width: 500px) {
    .wordmark {
        font-size: 25px;
    }
}
</style>
