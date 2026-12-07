<template>
  <section id="experience" class="scroll-mt-24 border-theme bg-primary">
    <div class="mx-auto max-w-5xl px-4 py-16 sm:px-6 sm:py-20">
      <h2 class="text-2xl font-bold tracking-tight text-primary">Experience</h2>
      <ol class="mt-12 space-y-12">
        <li v-for="role in roles" :key="role.id" class="border-theme">
          <div class="flex flex-col gap-1 sm:flex-row sm:items-baseline sm:justify-between">
            <div>
              <h3 class="text-lg font-semibold text-primary">{{ role.title }}</h3>
              <p class="text-sm font-medium text-primary">{{ role.company }}</p>
            </div>
            <p class="text-sm text-primary">{{ role.period }}</p>
          </div>
          <p class="mt-4 space-y-2 text-secondary">
            {{ role.description }}
          </p>
          <ul class="mt-4 space-y-2 text-sm leading-relaxed text-primary">
            <li v-for="bullet in role.bullets" :key="bullet" class="flex gap-2">
              <span class="text-primary" aria-hidden="true">—</span>
              <span>{{ bullet }}</span>
            </li>
          </ul>
          <p class="mt-4 space-y-2 text-sm leading-relaxed text-primary">
            <strong>Engineering focus: </strong>
            <span>{{ role.focus }}</span>
          </p>
        </li>
      </ol>
    </div>
  </section>
</template>

<script setup lang="ts">
const roles = [
  {
    id: '1',
    title: 'Senior Full-Stack Engineer',
    company: 'Turing',
    period: '2026 — Present',
    description: 'Contributed to the development and modernization of a data-intensive medical research platform using Vue.js, Python, Flask, and PostgreSQL.',
    bullets: [
      'Work across frontend, backend, and database layers within a three-developer international engineering team.',
      'Evolve authentication and authorization mechanisms to support new roles and permissions while preserving compatibility with existing access rules.',
      'Develop advanced search filters for medical research data, considering query performance and existing application behavior.',
      'Build integrated documentation capabilities that help users understand application features without disrupting established workflows.',
      'Improve frontend maintainability and usability by refactoring legacy Vue components and addressing performance issues.',
      'Created technical documentation about the entire application and their apps, with the purpose of feeding AI Agents'
    ],
    focus: 'Front-end focus, interface modernization, data engineering, bugs fixing and performance improvement',
  },
  {
    id: '2',
    title: 'Mid Full-Stack Developer',
    company: 'Jtech/Veolia',
    period: '2022 — 2026',
    description: 'Contributed to the modernization of an enterprise application originally developed in Java, helping transition existing functionality to a Vue 3 frontend.',
    bullets: [
      'Participated in the migration and modernization of frontend functionality while preserving existing business workflows.',
      'Worked with Vue 3 components using both Options API and Composition API',
      'Took a leading role in investigating and resolving frontend bugs during application evolution',
      'Migrated a WebSocket-based customer service workflow to the modernized frontend, enabling real-time notifications for incoming customer interactions',
      'Collaborated on frontend and backend integration to maintain the continuity of customer service operations',
    ],
    focus: 'Legacy systems, interface modernization, front-end focus, and relational databases',
  },
  {
    id: '3',
    title: 'Mid Full-Stack Developer',
    company: 'Solinftec',
    period: '2021 — 2022',
    description: 'Contributed to the development of agricultural automation solutions, working across frontend, backend, and database layers with Java, Spring Boot, Vue.js, TypeScript, and Oracle PL/SQL.',
    bullets: [
      'Participated in the development of an agricultural automation platform, including REST API implementation and discussions about business requirements.',
      'Developed functionality that allowed users to monitor harvesting information and switch between different locations through the application interface.',
      'Combined Oracle PL/SQL procedures with reactive frontend updates using Vue.js and Observables.',
      'Collaborated with other developers through code reviews and feature development'
    ],
    focus: 'Business logic, reactive applications, REST API development, and relational databases.'
  },
  {
    id: '4',  
    title: 'Junior Full-Stack Developer',
    company: 'FMX',
    period: '2018 — 2021',
    description: 'Worked on the maintenance and evolution of three legacy enterprise applications across different business domains, contributing to frontend, backend, and database development.',
    bullets: [
      'Investigated and resolved issues in existing applications while implementing new business features.',
      'Worked as the sole developer on the final assigned project, communicating directly with the customer to understand requirements and deliver solutions.',    
      'Developed a Python automation that transformed spreadsheet data into a structured text file required by an existing business process.',
      'Reduced a recurring manual task from approximately 4–6 hours to 10–60 seconds through automation.'
    ],
    focus: 'Legacy systems, process automation, customer collaboration, and measurable operational improvements.'
  },
] as const
</script>
