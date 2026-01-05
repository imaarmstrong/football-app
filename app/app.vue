<script setup>
import { SpeedInsights } from "@vercel/speed-insights/nuxt"
import { Analytics } from '@vercel/analytics/nuxt'
import { ref, computed } from 'vue'
const config = useRuntimeConfig()

// add Google Fonts Work Sans
useHead({
  title: 'EFL Championship - Standings',
  meta: [
    { name: 'description', content: 'Developed using Nuxt4 and Tailwind.' },
  ],
  link: [
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Work+Sans:wght@300;400;600;700&display=swap'
    }
  ]
})

// API-Football Configuration
const apiKey = config.public.apiKey
const baseUrl = 'https://v3.football.api-sports.io'
const leagueId = 40
const season = ref(2021)

// Headers required by API-Football
const apiHeaders = {
  'x-apisports-key': apiKey,
  'x-rapidapi-host': 'v3.football.api-sports.io'
}

const { data: standings, pending: loadingStandings, error: errorStandings } = await useFetch(`${baseUrl}/standings`, {
  query: { league: leagueId, season },
  headers: apiHeaders,
  watch: [season]
})

const { data: fixtures, pending: loadingFixtures, error: errorFixtures } = await useFetch(`${baseUrl}/fixtures`, {
  query: { league: leagueId, season, status: 'NS', next: 10 },
  headers: apiHeaders,
  watch: [season]
})

function rowClass(rank) {
  const r = Number(rank)
  if (!r) return ''
  if (r <= 2) return 'bg-emerald-50'
  if (r <= 6) return 'bg-yellow-50'
  if (r >= 22) return 'bg-rose-50'
  return 'bg-white'
}

// keep the form semantics — applying season via form submit (watch already triggers fetch)
function applySeason() {
  // no-op: useFetch is watching `season` and will refetch automatically
}

// New: parse the short form string (e.g. "WDDWL") into characters
function parseForm(form) {
  if (!form) return []
  return String(form).replace(/\s+/g, '').split('')
}

// New: map a result char to Tailwind classes (W = green, D = grey, L = red)
function formClass(ch) {
  if (ch === 'W') return 'w-6 h-6 inline-flex items-center justify-center rounded-full text-xs font-semibold text-white bg-emerald-600'
  if (ch === 'D') return 'w-6 h-6 inline-flex items-center justify-center rounded-full text-xs font-semibold text-white bg-gray-400'
  if (ch === 'L') return 'w-6 h-6 inline-flex items-center justify-center rounded-full text-xs font-semibold text-white bg-rose-600'
  return 'text-xs text-slate-500'
}

// computed league logo (safely reads from the standings response)
const leagueLogo = computed(() => {
  return standings?.value?.response?.[0]?.league?.logo ?? ''
})
</script>

<template>
  <div class="max-w-6xl mx-auto p-6">
    <div class="bg-gradient-to-r from-sky-600 to-indigo-600 text-white rounded-lg shadow-lg p-5 mb-6">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div class="flex items-center gap-4">
          <!-- league logo -->
          <img v-if="leagueLogo" :src="leagueLogo" alt="League logo" class="w-10 h-10 object-contain rounded" />
          <div>
            <h1 class="text-2xl font-bold">EFL Championship</h1>
            <p class="text-sm opacity-90">Season <span class="font-medium">{{ season }}</span></p>
          </div>
        </div>

        <!-- kept as a form per request -->
        <form @submit.prevent="applySeason" class="flex items-center gap-3">
          <label for="season-select" class="text-sm text-white/90">Season</label>
          <select id="season-select" v-model="season" class="bg-white text-slate-800 rounded-md px-3 py-1 shadow-sm">
            <option :value="2021">2021</option>
            <option :value="2022">2022</option>
            <option :value="2023">2023</option>
            <option :value="2024">2024</option>
          </select>
        </form>
      </div>
    </div>

    <div class="grid grid-cols-1">
      <section class="col-span-1 lg:col-span-1">
        <div class="bg-white rounded-lg shadow p-4">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-semibold">League Table</h2>
            <div class="text-sm text-gray-500">
              <span v-if="loadingStandings">Loading…</span>
              <span v-else-if="errorStandings" class="text-rose-600">Error</span>
            </div>
          </div>

          <div v-if="loadingStandings" class="space-y-2 animate-pulse">
            <div class="h-3 bg-gray-200 rounded w-3/4"></div>
            <div class="h-3 bg-gray-200 rounded w-5/6"></div>
            <div class="h-3 bg-gray-200 rounded w-2/3"></div>
          </div>

          <div v-else-if="standings?.response?.[0]?.league?.standings?.[0]" class="overflow-x-auto">
            <table class="min-w-full border-collapse">
              <thead class="text-xs text-slate-500 uppercase">
                <tr>
                  <th class="text-left px-3 py-2">Pos</th>
                  <th class="text-left px-3 py-2">Team</th>
                  <th class="text-right px-3 py-2">P</th>
                  <th class="text-right px-3 py-2">GD</th>
                  <th class="text-right px-3 py-2">Pts</th>
                </tr>
              </thead>
              <tbody class="text-sm">
                <tr v-for="team in standings.response[0].league.standings[0]" :key="team.team.id" :class="rowClass(team.rank) + ' hover:shadow-sm'">
                  <td class="px-3 py-3">
                    <div class="inline-flex items-center gap-2">
                      <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 text-white text-sm font-semibold">{{ team.rank }}</span>
                    </div>
                  </td>
                  <td class="px-3 py-3">
                    <div class="flex items-center gap-3">
                      <img :src="team.team.logo" alt="logo" class="w-8 h-8 object-contain team-logo" />
                      <div>
                        <div class="font-bold text-slate-900">{{ team.team.name }}</div>
                        <!-- Replaced plain text with colored badges for W / D / L -->
                        <div class="flex items-center gap-1 mt-1">
                          <template v-if="team.form">
                            <span v-for="(c, i) in parseForm(team.form)" :key="i" :class="formClass(c)">{{ c }}</span>
                          </template>
                          <span v-else class="text-xs text-slate-500">—</span>
                        </div>
                      </div>
                    </div>
                  </td>
                  <!-- Use lowercase `all` (API-Football returns `all.played`), fallback to team.played -->
                  <td class="px-3 py-3 text-right text-slate-700">{{ team.all?.played ?? team.played ?? '—' }}</td>
                  <td class="px-3 py-3 text-right text-slate-700">{{ team.goalsDiff ?? team.goalDifference }}</td>
                  <td class="px-3 py-3 text-right">
                    <span class="inline-block bg-slate-100 px-2 py-1 rounded font-semibold text-slate-800">{{ team.points }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <div v-else class="text-sm text-slate-500">No standings available.</div>
        </div>
      </section>
    </div>
  </div>
  <SpeedInsights/>
  <Analytics/>
</template>

<style>
/* apply Work Sans globally */
:root {
  --app-sans: "Work Sans", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}

html, body {
  font-family: var(--app-sans);
}

/* keep component-local sizes from before */
.team-logo { width: 32px; height: 32px; object-fit: contain; }
</style>
