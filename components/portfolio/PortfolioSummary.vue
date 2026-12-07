<template>
  <section id="summary" class="scroll-mt-24 bg-primary border-theme">
    <div class="mx-auto max-w-5xl px-4 py-16 sm:px-6 sm:py-20">
      <h2 class="text-2xl font-bold tracking-tight text-primary">At a glance</h2>
      <div class="mt-8 grid gap-10 lg:grid-cols-3">
        <div class="lg:col-span-2 split-paragraphs">
          <p class="text-lg leading-relaxed text-primary">
            {{ summary }}
          </p>
          <ul class="mt-6 space-y-3 text-primary">
            <li v-for="point in proofPoints" :key="point" class="flex gap-3">
              <span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-primary" aria-hidden="true" />
              <span>{{ point }}</span>
            </li>
          </ul>
        </div>
        <aside class="rounded-2xl border border-theme bg-primary p-6 shadow-sm">
          <h3 class="text-sm font-semibold uppercase tracking-wide text-primary">Focus</h3>
          <ul class="mt-4 space-y-2 text-sm text-primary">
            <li v-for="item in focusAreas" :key="item">{{ item }}</li>
          </ul>
        </aside>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const summary =
  "I build, modernize, and maintain enterprise applications, with a focus on solving complex engineering problems, improving performance, and delivering maintainable software.\nWith 8+ years of experience across frontend, backend, and database development, I've worked on legacy system modernization, real-time applications, authentication and authorization, process automation, and data-intensive platforms.\nCurrently working with an international engineering team, I contribute to the evolution of a medical research platform using Vue.js, Python, Flask, and PostgreSQL.\nMy core technical expertise includes Java, Spring Boot, Vue.js, TypeScript, Python, and relational databases."

const proofPoints = [
  'Delivers vertical slices: data model, APIs, UI, deployment, and monitoring hooks when needed.',
  'Writes for the next maintainer—tests where they earn their keep, docs where ambiguity hurts.',
  'Partners with product and design; translates constraints into shippable increments.',
] as const

const focusAreas = [
  'TypeScript / Node ecosystems',
  'Vue & React SPAs, Nuxt & SSR',
  'REST & event-driven integrations',
  'PostgreSQL, caching, performance',
  'CI/CD, cloud primitives, security hygiene',
] as const
</script>

<style scoped>
.split-paragraphs {
  /* Forces the browser to render actual \n line breaks */
  white-space: pre-line; 
  
  /* Optional: Adjust line-height to make them look like distinct paragraphs */
  line-height: 1.8; 
}
</style>
