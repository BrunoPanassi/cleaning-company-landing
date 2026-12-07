<template>
  <section class="border-theme bg-primary">
    <div class="mx-auto max-w-5xl px-4 py-20 sm:px-6 sm:py-24 split-paragraphs">
      <p class="text-sm font-medium uppercase tracking-wide text-primary">Senior full-stack engineer</p>
      <h1 class="mt-4 max-w-3xl text-4xl font-bold tracking-tight text-primary sm:text-5xl">
        Building and modernizing enterprise applications through fullstack engineering, performance optimization, and thoughtful technical decisions.
      </h1>
      <p class="mt-6 max-w-2xl text-lg leading-relaxed text-primary">
        {{ "Senior Fullstack Software Engineer with 8+ years of experience across Java, Spring Boot, Vue.js, TypeScript, Python, and relational databases.\nCurrently collaborating with an international engineering team on data-intensive applications." }}
      </p>
      <div class="mt-10 flex flex-wrap gap-4">
        <a
          href="#experience"
          class="inline-flex items-center justify-center rounded-full border border-theme px-6 py-3 text-sm font-semibold text-primary text-button bg-button transition"
        >
          View experience
        </a>
        <NuxtLink
          to="/blog"
          class="inline-flex items-center justify-center rounded-full border border-theme px-6 py-3 text-sm font-semibold text-primary text-button bg-button transition hover:border-slate-400 hover:bg-slate-50"
        >
          Read the blog
        </NuxtLink>
      </div>
    </div>
  </section>
</template>

<style scoped>
.split-paragraphs {
  /* Forces the browser to render actual \n line breaks */
  white-space: pre-line; 
  
  /* Optional: Adjust line-height to make them look like distinct paragraphs */
  line-height: 1.8; 
}

</style>
