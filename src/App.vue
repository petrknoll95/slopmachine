<template>
  <main class="min-h-screen bg-stone-950 text-stone-100">
    <div
      class="mx-auto flex min-h-screen max-w-5xl flex-col justify-center px-6 py-16 sm:px-10"
    >
      <p class="text-xs font-semibold uppercase tracking-[0.35em] text-emerald-300">
        Vue 3 + Vite + Tailwind CSS v4
      </p>
      <h1 class="mt-6 max-w-3xl text-5xl font-semibold tracking-tight sm:text-7xl">
        slopmachine is ready.
      </h1>
      <p class="mt-6 max-w-2xl text-lg leading-8 text-stone-300">
        Start building in
        <code class="rounded-md bg-white/10 px-2 py-1 text-sm text-stone-100">src/App.vue</code>.
        Tailwind is configured through the official Vite plugin, so utility classes work out of
        the box.
      </p>

      <div class="mt-10 flex flex-col gap-4 sm:flex-row">
        <a
          class="inline-flex items-center justify-center rounded-full border border-white/15 bg-white/10 px-5 py-3 text-sm font-medium transition hover:bg-white/15"
          href="https://vuejs.org/"
          target="_blank"
          rel="noreferrer"
        >
          Vue Docs
        </a>
        <a
          class="inline-flex items-center justify-center rounded-full border border-emerald-400/30 bg-emerald-400/10 px-5 py-3 text-sm font-medium text-emerald-200 transition hover:bg-emerald-400/15"
          href="https://tailwindcss.com/docs/installation/using-vite"
          target="_blank"
          rel="noreferrer"
        >
          Tailwind Setup
        </a>
      </div>

      <div class="mt-12 grid gap-4 sm:grid-cols-2">
        <section class="rounded-3xl border border-white/10 bg-white/5 p-6 backdrop-blur">
          <p class="text-sm text-stone-400">Start the dev server</p>
          <code class="mt-3 block text-sm text-emerald-300">npm run dev</code>
        </section>
        <section class="rounded-3xl border border-white/10 bg-white/5 p-6 backdrop-blur">
          <p class="text-sm text-stone-400">Build for production</p>
          <code class="mt-3 block text-sm text-emerald-300">npm run build</code>
        </section>
      </div>
    </div>
  </main>
</template>
