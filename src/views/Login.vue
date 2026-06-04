<script setup>
import { computed, onBeforeUnmount, ref } from 'vue'
import {
  ChartBarIcon,
  ClockIcon,
  EnvelopeIcon,
  IdentificationIcon,
  LockClosedIcon,
  MapIcon,
  ShieldCheckIcon,
  TruckIcon,
  UserGroupIcon,
} from '@heroicons/vue/24/outline'

const mode = ref('sign-in')
const cardPulse = ref(false)
let pulseTimer

const isSignIn = computed(() => mode.value === 'sign-in')

const isSignUp = computed(() => mode.value === 'sign-up')

const authTitle = computed(() => (isSignIn.value ? 'Sign in' : 'Create account'))

const authSubtitle = computed(() =>
  isSignIn.value
    ? 'Welcome back to the DATSCO Monitoring System.'
    : 'Set up your DATSCO account to start monitoring operations.',
)

const authActionLabel = computed(() => (isSignIn.value ? 'Sign in' : 'Create account'))

const passwordLabel = computed(() => (isSignIn.value ? 'Password' : 'Create password'))

const passwordPlaceholder = computed(() =>
  isSignIn.value ? 'Enter your password' : 'Use at least 8 characters',
)

const formHint = computed(() =>
  isSignIn.value
    ? 'Use your verified DATSCO email and password.'
    : 'All fields are required to create a new account.',
)

const highlights = [
  'Drivers, marshals, fleet, dispatch, attendance, expenses, and income in one place.',
  'Built for operational visibility with a clean workflow for daily monitoring.',
  'Designed for cooperative teams that need fast access and simple controls.',
]

const stats = [
  { value: '2018', label: 'established' },
  { value: '24/7', label: 'monitoring' },
  { value: '1', label: 'unified platform' },
]

const signupNotes = [
  'Use a company email so the account can be verified quickly.',
  'Choose a password with at least 8 characters and a mix of letters and numbers.',
]

const analytics = [
  { label: 'Trips today', value: '128', icon: ChartBarIcon },
  { label: 'On time', value: '96%', icon: ClockIcon },
  { label: 'Active units', value: '42', icon: UserGroupIcon },
]

const floatingIcons = [
  { label: 'Fleet', positionClass: 'floating-icon--fleet', icon: TruckIcon },
  { label: 'Dispatch', positionClass: 'floating-icon--dispatch', icon: MapIcon },
  { label: 'Attendance', positionClass: 'floating-icon--attendance', icon: ClockIcon },
  { label: 'Operations', positionClass: 'floating-icon--operations', icon: ShieldCheckIcon },
]

const switchMode = (targetMode) => {
  mode.value = targetMode

  if (targetMode === 'sign-up') {
    cardPulse.value = false
    window.clearTimeout(pulseTimer)
    requestAnimationFrame(() => {
      cardPulse.value = true
      pulseTimer = window.setTimeout(() => {
        cardPulse.value = false
      }, 620)
    })
  }
}

onBeforeUnmount(() => {
  window.clearTimeout(pulseTimer)
})
</script>

<template>
  <main
    :class="['login-shell', { 'is-sign-up': isSignUp }]"
    class="grid h-[100dvh] min-h-[100dvh] overflow-hidden bg-[#f6f8fc] lg:grid-cols-[1.1fr_minmax(24rem,0.9fr)]"
  >
    <section
      class="relative isolate flex flex-col justify-between overflow-hidden bg-[#0b1d54] px-4 py-4 text-white sm:px-6 sm:py-5 lg:px-10 lg:py-8"
    >
      <div class="pointer-events-none absolute inset-0 z-0 overflow-hidden">
        <div class="absolute -right-24 -top-16 h-72 w-72 rounded-full bg-white/5 blur-[2px]"></div>
        <div
          class="absolute -bottom-24 -left-20 h-56 w-56 rounded-full bg-white/5 blur-[2px]"
        ></div>
        <div
          v-for="item in floatingIcons"
          :key="item.label"
          :class="['floating-icon', item.positionClass]"
          aria-hidden="true"
        >
          <component :is="item.icon" class="h-4 w-4 text-[#ffca55]" />
          <span>{{ item.label }}</span>
        </div>
      </div>

      <div class="relative z-10 flex items-center gap-3 self-start">
        <div
          class="flex h-16 w-16 items-center justify-center rounded-full border border-white/15 bg-white/10 shadow-[0_0_0_3px_rgba(255,255,255,0.08)] backdrop-blur-sm sm:h-17 sm:w-17"
        >
          <span class="text-[0.62rem] font-semibold uppercase tracking-[0.24em] text-white/75">
            Logo
          </span>
        </div>
        <div class="leading-none">
          <p
            class="m-0 text-[1.1rem] font-extrabold tracking-[0.04em] text-[#ffca55] sm:text-[1.2rem]"
          >
            DATSCO
          </p>
          <p class="m-0 mt-1 text-[0.68rem] tracking-[0.22em] text-white/70 sm:text-[0.74rem]">
            MONITORING SYSTEM
          </p>
        </div>
      </div>

      <div class="relative z-10 mt-3 max-w-[38rem] lg:mt-0">
        <p class="mb-3 text-sm text-white/80 sm:text-base">Diamond Transport Service Cooperative</p>
        <h1
          class="max-w-[26rem] text-[clamp(1.8rem,3.8vw,4rem)] font-black leading-[1.03] tracking-[-0.04em] text-[#ffca55]"
        >
          Operational monitoring for a modern transport cooperative.
        </h1>
        <p
          class="mt-4 max-w-[33rem] text-[clamp(0.92rem,1.3vw,1rem)] leading-6 text-white/80 sm:leading-7"
        >
          Equality. Equity. Solidarity. A unified monitoring platform for drivers, marshals, fleet,
          dispatch, and the teams that keep the cooperative moving.
        </p>

        <div class="analytics-row mt-4 grid max-w-[34rem] grid-cols-3 gap-2 sm:mt-5 sm:gap-3">
          <div
            v-for="item in analytics"
            :key="item.label"
            class="analytics-card rounded-2xl border border-white/10 bg-white/8 px-3 py-3 shadow-[0_10px_24px_rgba(8,18,54,0.18)] backdrop-blur-md sm:px-4 sm:py-4"
          >
            <div class="flex items-center gap-2">
              <component
                :is="item.icon"
                class="h-4 w-4 text-[#ffca55] sm:h-5 sm:w-5"
                aria-hidden="true"
              />
              <strong class="text-[1rem] font-semibold text-[#fff4cb] sm:text-[1.15rem]">
                {{ item.value }}
              </strong>
            </div>
            <p
              class="m-0 mt-1 text-[0.68rem] uppercase tracking-[0.08em] text-white/70 sm:text-[0.78rem]"
            >
              {{ item.label }}
            </p>
          </div>
        </div>

        <ul
          class="hero-list mt-4 grid gap-2.5 p-0 text-[0.92rem] leading-6 text-white/80 sm:mt-5 sm:gap-3 sm:text-[0.96rem] lg:mt-6"
        >
          <li
            v-for="item in highlights"
            :key="item"
            class="relative list-none pl-4 before:absolute before:left-0 before:top-2 before:h-1 before:w-1 before:rounded-full before:bg-[#ffca55]"
          >
            {{ item }}
          </li>
        </ul>

        <div class="stats-grid mt-5 grid grid-cols-3 gap-3 sm:mt-6 sm:gap-4">
          <div
            v-for="stat in stats"
            :key="stat.label"
            class="rounded-2xl border border-white/10 bg-white/6 px-4 py-4 backdrop-blur-md sm:px-5 sm:py-5"
          >
            <strong class="block text-[1.05rem] font-bold text-[#fff2c8] sm:text-[1.2rem]">
              {{ stat.value }}
            </strong>
            <span
              class="mt-1 block text-[0.68rem] uppercase tracking-[0.08em] text-white/75 sm:text-[0.78rem]"
            >
              {{ stat.label }}
            </span>
          </div>
        </div>
      </div>

      <p class="relative z-10 mt-3 text-[0.78rem] text-white/55 sm:text-sm">
        © DATSCO 2018 — Internal Use Only
      </p>
    </section>

    <section
      class="flex items-center justify-center bg-[#f6f8fc] px-4 py-4 sm:px-6 sm:py-6 lg:px-8"
    >
      <div
        :class="['auth-card', { 'auth-card--pulse': cardPulse }]"
        class="w-full max-w-[31rem] rounded-[1.35rem] border border-[#10215814] bg-white/95 px-4 py-5 shadow-[0_16px_36px_rgba(15,23,42,0.14)] sm:px-5 sm:py-6 lg:px-6 lg:py-7"
      >
        <header>
          <div>
            <h2 class="m-0 text-[1.55rem] font-bold leading-tight text-slate-900 sm:text-[1.9rem]">
              {{ authTitle }}
            </h2>
            <p class="m-0 mt-1 text-sm text-slate-500 sm:text-[0.98rem]">{{ authSubtitle }}</p>
          </div>

          <div
            class="auth-tabs mt-4 grid grid-cols-2 rounded-2xl bg-slate-100 p-1 shadow-[inset_0_1px_2px_rgba(15,23,42,0.06)]"
          >
            <button
              type="button"
              :class="[
                'auth-tab cursor-pointer rounded-xl px-4 py-2.5 text-sm font-semibold transition-all duration-200 ease-out',
                isSignIn
                  ? 'auth-tab--active text-slate-900'
                  : 'text-slate-500 hover:text-slate-700',
              ]"
              @click="switchMode('sign-in')"
              :aria-pressed="isSignIn"
            >
              Sign in
            </button>
            <button
              type="button"
              :class="[
                'auth-tab cursor-pointer rounded-xl px-4 py-2.5 text-sm font-semibold transition-all duration-200 ease-out',
                !isSignIn
                  ? 'auth-tab--active text-slate-900'
                  : 'text-slate-500 hover:text-slate-700',
              ]"
              @click="switchMode('sign-up')"
              :aria-pressed="!isSignIn"
            >
              Sign up
            </button>
          </div>
        </header>

        <p class="typing-line mt-4 text-xs text-slate-500 sm:text-sm">{{ formHint }}</p>

        <form class="mt-4 grid gap-3 sm:gap-3.5" @submit.prevent>
          <Transition name="expand-fade">
            <div v-if="isSignUp" class="grid gap-3 sm:grid-cols-2">
              <label class="field-card grid gap-1.5">
                <span class="field-label">First name</span>
                <div class="field-control">
                  <UserGroupIcon class="field-svg" aria-hidden="true" />
                  <input type="text" placeholder="First name" autocomplete="given-name" />
                </div>
              </label>

              <label class="field-card grid gap-1.5">
                <span class="field-label">Last name</span>
                <div class="field-control">
                  <IdentificationIcon class="field-svg" aria-hidden="true" />
                  <input type="text" placeholder="Last name" autocomplete="family-name" />
                </div>
              </label>
            </div>
          </Transition>

          <label class="field-card grid gap-1.5">
            <span class="field-label">Email</span>
            <div class="field-control">
              <EnvelopeIcon class="field-svg" aria-hidden="true" />
              <input type="email" placeholder="name@example.com" autocomplete="email" />
            </div>
          </label>

          <label class="field-card grid gap-1.5">
            <span
              class="flex items-center justify-between gap-3 text-sm text-slate-700 sm:text-[0.98rem]"
            >
              <span>{{ passwordLabel }}</span>
              <a
                href="#"
                class="text-xs text-blue-600 no-underline transition hover:text-blue-700 sm:text-sm"
              >
                Forgot password?
              </a>
            </span>
            <div class="field-control">
              <LockClosedIcon class="field-svg" aria-hidden="true" />
              <input
                type="password"
                :placeholder="passwordPlaceholder"
                autocomplete="current-password"
              />
            </div>
          </label>

          <Transition name="expand-fade">
            <label v-if="isSignUp" class="field-card grid gap-1.5">
              <span class="field-label">Confirm password</span>
              <div class="field-control">
                <ShieldCheckIcon class="field-svg" aria-hidden="true" />
                <input type="password" placeholder="Repeat password" autocomplete="new-password" />
              </div>
            </label>
          </Transition>

          <div
            v-if="isSignUp"
            class="signup-notes grid gap-2 rounded-2xl bg-slate-50 p-3 text-xs text-slate-600 sm:p-4 sm:text-sm"
          >
            <p class="m-0 font-medium text-slate-700">Password tips</p>
            <ul class="m-0 grid gap-1.5 pl-4">
              <li v-for="note in signupNotes" :key="note">{{ note }}</li>
            </ul>
          </div>

          <button
            class="mt-1 cursor-pointer rounded-xl bg-[linear-gradient(180deg,#163b9a_0%,#112f82_100%)] px-4 py-3 text-base font-semibold text-white shadow-[0_10px_22px_rgba(17,47,130,0.25)] transition hover:-translate-y-0.5 hover:brightness-105 hover:shadow-[0_14px_28px_rgba(17,47,130,0.28)]"
            type="submit"
          >
            {{ authActionLabel }}
          </button>
        </form>
      </div>
    </section>
  </main>
</template>

<style scoped>
:global(html),
:global(body),
:global(#app) {
  width: 100%;
  height: 100%;
}

:global(*) {
  box-sizing: border-box;
}

:global(button),
:global(input) {
  font: inherit;
}

.login-shell {
  min-height: 100dvh;
}

.auth-card {
  max-height: calc(100dvh - 2rem);
}

.auth-card--pulse {
  animation: cardPulse 620ms cubic-bezier(0.2, 0.8, 0.2, 1);
}

.auth-tabs {
  gap: 0.25rem;
}

.auth-tab {
  position: relative;
}

.auth-tab--active {
  background: #ffffff;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
}

.auth-tab--active::after {
  content: '';
  position: absolute;
  left: 1rem;
  right: 1rem;
  bottom: 0.2rem;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, #163b9a 0%, #2f66db 100%);
  transition:
    left 200ms ease-out,
    right 200ms ease-out,
    transform 200ms ease-out,
    opacity 200ms ease-out;
}

input::placeholder {
  color: #94a3b8;
}

.field-svg {
  width: 1rem;
  height: 1rem;
  flex: none;
  color: #8da0bb;
}

.field-card {
  min-width: 0;
}

.field-label {
  font-size: 0.93rem;
  font-weight: 600;
  color: #334155;
}

.field-control {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  border: 1px solid #dbe4f0;
  border-radius: 0.95rem;
  background: linear-gradient(180deg, #ffffff 0%, #fbfcfe 100%);
  padding: 0.05rem 0.9rem;
  box-shadow:
    0 1px 1px rgba(15, 23, 42, 0.02),
    inset 0 1px 0 rgba(255, 255, 255, 0.8);
  transition:
    border-color 0.18s ease,
    box-shadow 0.18s ease,
    transform 0.18s ease;
}

.field-control:focus-within {
  border-color: #5a87ff;
  box-shadow: 0 0 0 4px rgba(47, 106, 255, 0.12);
  transform: translateY(-1px);
}

.field-control input {
  width: 100%;
  border: 0;
  background: transparent;
  padding: 0.86rem 0;
  color: #0f172a;
  outline: none;
}

.field-icon {
  flex: none;
  width: 1rem;
  height: 1rem;
  color: #8da0bb;
}

.field-icon--person,
.field-icon--mail,
.field-icon--lock {
  position: relative;
}

.field-icon--person::before {
  content: '';
  position: absolute;
  left: 0.18rem;
  top: 0.08rem;
  width: 0.48rem;
  height: 0.48rem;
  border-radius: 999px;
  border: 1.8px solid currentColor;
}

.field-icon--person::after {
  content: '';
  position: absolute;
  left: 0.08rem;
  bottom: 0.02rem;
  width: 0.64rem;
  height: 0.34rem;
  border: 1.8px solid currentColor;
  border-top-left-radius: 0.48rem;
  border-top-right-radius: 0.48rem;
  border-bottom: 0;
}

.field-icon--mail::before {
  content: '';
  position: absolute;
  inset: 0.08rem 0;
  border-radius: 0.2rem;
  border: 1.8px solid currentColor;
}

.field-icon--mail::after {
  content: '';
  position: absolute;
  left: 0.14rem;
  top: 0.18rem;
  width: 0.5rem;
  height: 0.34rem;
  border-left: 1.8px solid currentColor;
  border-bottom: 1.8px solid currentColor;
  transform: skewY(-35deg) rotate(-45deg);
}

.field-icon--lock::before {
  content: '';
  position: absolute;
  left: 0.16rem;
  top: 0.38rem;
  width: 0.56rem;
  height: 0.42rem;
  border-radius: 0.16rem;
  border: 1.8px solid currentColor;
}

.field-icon--lock::after {
  content: '';
  position: absolute;
  left: 0.3rem;
  top: 0.12rem;
  width: 0.28rem;
  height: 0.22rem;
  border: 1.8px solid currentColor;
  border-bottom: 0;
  border-top-left-radius: 0.3rem;
  border-top-right-radius: 0.3rem;
}

.floating-icon {
  position: absolute;
  z-index: 0;
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.06));
  padding: 0.55rem 0.8rem;
  color: rgba(255, 247, 216, 0.98);
  font-size: 0.71rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  backdrop-filter: blur(14px);
  animation: floatY 6s ease-in-out infinite;
}

.floating-icon__mark {
  position: relative;
  flex: none;
  display: inline-block;
}

.floating-icon__mark::before {
  content: '';
  position: absolute;
  inset: 0;
}

.floating-icon svg {
  width: 1rem;
  height: 1rem;
  flex: none;
}

.icon-bus,
.icon-route,
.icon-clock,
.icon-badge {
  width: 1rem;
  height: 1rem;
}

.icon-bus {
  border-radius: 0.22rem;
  background: #ffca55;
  box-shadow: inset 0 -0.18rem 0 rgba(17, 47, 130, 0.3);
}

.icon-bus::before,
.icon-bus::after {
  content: '';
  position: absolute;
  top: 0.18rem;
  width: 0.16rem;
  height: 0.16rem;
  border-radius: 999px;
  background: #112f82;
}

.icon-bus::before {
  left: 0.18rem;
}

.icon-bus::after {
  right: 0.18rem;
}

.icon-route {
  width: 1rem;
  height: 1rem;
  border-radius: 999px;
  border: 2px solid #ffca55;
}

.icon-route::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 0.14rem;
  width: 0.14rem;
  height: 0.72rem;
  transform: translateX(-50%);
  border-radius: 999px;
  background: #ffca55;
}

.icon-route::after {
  content: '';
  position: absolute;
  right: -0.03rem;
  top: 0.5rem;
  width: 0.34rem;
  height: 0.34rem;
  border-top: 2px solid #ffca55;
  border-right: 2px solid #ffca55;
  transform: rotate(45deg);
}

.icon-clock {
  width: 1rem;
  height: 1rem;
  border-radius: 999px;
  border: 2px solid #ffca55;
}

.icon-clock::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 50%;
  width: 0.11rem;
  height: 0.32rem;
  transform: translate(-50%, -100%);
  border-radius: 999px;
  background: #ffca55;
}

.icon-clock::after {
  content: '';
  position: absolute;
  left: 50%;
  top: 50%;
  width: 0.26rem;
  height: 0.11rem;
  transform: translate(0%, -50%);
  border-radius: 999px;
  background: #ffca55;
}

.icon-badge {
  width: 1rem;
  height: 1rem;
  border-radius: 999px;
  background: radial-gradient(circle at 35% 35%, #fff4cb 0 18%, #ffca55 19% 42%, #112f82 43% 100%);
}

.icon-chart,
.icon-trend {
  position: relative;
  width: 1rem;
  height: 1rem;
}

.icon-chart::before {
  content: '';
  position: absolute;
  left: 0.08rem;
  bottom: 0.1rem;
  width: 0.18rem;
  height: 0.38rem;
  border-radius: 999px;
  background: #ffca55;
  box-shadow:
    0.25rem 0 0 0 #ffca55,
    0.5rem -0.2rem 0 0 #ffca55;
}

.icon-chart::after {
  content: '';
  position: absolute;
  left: 0.1rem;
  bottom: 0.56rem;
  width: 0.68rem;
  height: 0.1rem;
  border-radius: 999px;
  background: rgba(255, 202, 85, 0.55);
}

.icon-trend::before {
  content: '';
  position: absolute;
  left: 0.06rem;
  top: 0.66rem;
  width: 0.64rem;
  height: 0.1rem;
  transform: rotate(-32deg);
  transform-origin: left center;
  border-radius: 999px;
  background: #ffca55;
}

.icon-trend::after {
  content: '';
  position: absolute;
  right: 0.02rem;
  top: 0.12rem;
  width: 0.28rem;
  height: 0.28rem;
  border-top: 2px solid #ffca55;
  border-right: 2px solid #ffca55;
  transform: rotate(45deg);
}

.floating-icon--fleet {
  top: 8.25rem;
  right: 2rem;
  animation-delay: 0s;
}

.floating-icon--dispatch {
  left: 1.75rem;
  top: 6.75rem;
  animation-delay: 1.1s;
}

.floating-icon--attendance {
  right: 8.5rem;
  bottom: 6rem;
  animation-delay: 2.2s;
}

.floating-icon--operations {
  left: 10rem;
  bottom: 7.5rem;
  animation-delay: 3s;
}

.auth-card {
  animation: cardRise 420ms ease-out both;
}

.auth-card :is(header, form, .signup-notes) {
  animation: contentFade 520ms ease-out both;
}

.auth-card :is(form) {
  animation-delay: 80ms;
}

.auth-card :is(.signup-notes) {
  animation-delay: 120ms;
}

.expand-fade-enter-active,
.expand-fade-leave-active {
  transition:
    opacity 180ms ease,
    transform 180ms ease,
    max-height 180ms ease;
  overflow: hidden;
}

.expand-fade-enter-from,
.expand-fade-leave-to {
  opacity: 0;
  transform: translateY(-8px) scale(0.99);
  max-height: 0;
}

.expand-fade-enter-to,
.expand-fade-leave-from {
  opacity: 1;
  transform: translateY(0) scale(1);
  max-height: 200px;
}

@media (max-width: 1023px) {
  :global(body) {
    overflow: hidden;
  }

  .login-shell {
    grid-template-columns: 1fr;
    grid-template-rows: minmax(0, 0.75fr) minmax(0, 1.25fr);
  }

  .auth-card {
    max-height: calc(100dvh - 1.5rem);
  }

  .floating-icon--dispatch {
    left: 1.2rem;
    top: 5.5rem;
  }
}

@media (max-width: 640px) {
  .login-shell {
    grid-template-rows: minmax(0, 0.68fr) minmax(0, 1.32fr);
  }

  .hero-list {
    display: none;
  }

  .stats-grid {
    display: none;
  }

  .auth-card {
    max-height: calc(100dvh - 1rem);
  }

  .floating-icon {
    display: none;
  }
}

@media (max-height: 860px) and (min-width: 1024px) {
  .hero-list,
  .stats-grid,
  .signup-notes {
    display: none;
  }

  .login-shell > section:first-child {
    padding-top: 1rem;
    padding-bottom: 1rem;
  }

  .login-shell > section:last-child {
    padding-top: 1rem;
    padding-bottom: 1rem;
  }

  .auth-card {
    padding-top: 1.1rem;
    padding-bottom: 1.1rem;
  }

  .login-shell h1 {
    font-size: clamp(1.65rem, 3vw, 2.8rem);
  }

  .login-shell input,
  .login-shell button,
  .login-shell .grid > button {
    padding-top: 0.75rem;
    padding-bottom: 0.75rem;
  }

  @keyframes cardPulse {
    0% {
      transform: scale(1);
      box-shadow: 0 16px 36px rgba(15, 23, 42, 0.14);
    }

    40% {
      transform: scale(1.015);
      box-shadow: 0 22px 40px rgba(17, 47, 130, 0.18);
    }

    100% {
      transform: scale(1);
      box-shadow: 0 16px 36px rgba(15, 23, 42, 0.14);
    }
  }
  .floating-icon--operations {
    left: 6.5rem;
  }
}

@keyframes floatY {
  0%,
  100% {
    transform: translateY(0) translateX(0);
  }

  50% {
    transform: translateY(-10px) translateX(4px);
  }
}

@keyframes cardRise {
  from {
    opacity: 0;
    transform: translateY(14px) scale(0.985);
  }

  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes contentFade {
  from {
    opacity: 0;
    transform: translateY(8px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
