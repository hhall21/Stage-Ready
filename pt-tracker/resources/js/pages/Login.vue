<script setup lang="ts">
import { Link, router } from '@inertiajs/vue3';
import { ref } from 'vue';
import AuthShell from '@/components/AuthShell.vue';
import { api, message } from '@/lib/tracker-api';
import type { TrackerUser } from '@/lib/tracker-api';
import type { AccountNavigation } from '@/types';
const props = withDefaults(
    defineProps<{ next?: string; passwordReset?: boolean }>(),
    { next: '/dashboard', passwordReset: false },
);
const email = ref('');
const password = ref('');
const showPassword = ref(false);
const busy = ref(false);
const error = ref('');
async function login() {
    busy.value = true;
    error.value = '';
    try {
        const response = await api<{
            data: TrackerUser;
            navigation: AccountNavigation;
        }>('/api/login', 'POST', {
            email: email.value,
            password: password.value,
        });
        password.value = '';
        router.visit(
            props.next === '/dashboard' ? response.navigation.href : props.next,
        );
    } catch (cause) {
        error.value = message(cause);
    } finally {
        busy.value = false;
    }
}
</script>
<template>
    <AuthShell title="Member login" heading="Sign in">
        <p class="auth-intro">
            Open your training plans, check-ins and coaching records.
        </p>
        <form class="account-fields" @submit.prevent="login">
            <p v-if="passwordReset" class="notice" role="status">
                Password updated. Sign in with your new password.
            </p>
            <p v-if="error" class="notice" role="alert">{{ error }}</p>
            <label>
                Email address
                <input
                    v-model="email"
                    name="email"
                    type="email"
                    autocomplete="username"
                    required
                    placeholder="you@example.com"
                />
            </label>
            <div class="password-group">
                <div class="password-label">
                    <label for="login-password">Password</label>
                    <Link href="/forgot-password" class="text-link"
                        >Forgot your password?</Link
                    >
                </div>
                <div class="password-input">
                    <input
                        id="login-password"
                        v-model="password"
                        name="password"
                        :type="showPassword ? 'text' : 'password'"
                        autocomplete="current-password"
                        required
                    />
                    <button
                        type="button"
                        class="password-toggle"
                        :aria-label="
                            showPassword ? 'Hide password' : 'Show password'
                        "
                        aria-controls="login-password"
                        @click="showPassword = !showPassword"
                    >
                        <svg viewBox="0 0 24 24" aria-hidden="true">
                            <path
                                d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z"
                            />
                            <circle cx="12" cy="12" r="3" />
                            <path
                                v-if="showPassword"
                                d="m3 3 18 18"
                                pathLength="1"
                            />
                        </svg>
                    </button>
                </div>
            </div>
            <button class="button" :disabled="busy">
                {{ busy ? 'Signing in…' : 'Sign in' }}
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M4 12h16m-7-7 7 7-7 7" />
                </svg>
            </button>
        </form>
        <div class="auth-footer">
            <p>
                New coach?
                <Link href="/register" class="text-link"
                    >Create an account</Link
                >
            </p>
            <p class="form-help">
                Clients join using the invitation from their coach.
            </p>
        </div>
    </AuthShell>
</template>
