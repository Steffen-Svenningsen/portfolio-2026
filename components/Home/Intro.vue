<template>
  <div class="space-y-6">
    <NuxtImg src="/avatar.png" alt="Steffen Svenningsen"
      class="ring-2 border ring-gray-200 border-gray-300 dark:ring-white/10 dark:border-gray-800 hover:ring-4 transition-all duration-300 bg-gray-200 dark:bg-gray-900 rounded-full h-12 w-12 sm:h-16 sm:w-16"
      sizes="48px sm:64px" placeholder format="webp" />
    <h1 class="text-xl font-bold tracking-tight text-gray-800 dark:text-gray-100">
      Steffen Svenningsen - Web Developer
    </h1>
    <p class="text-gray-900 dark:text-gray-400">
      I help businesses achieve real results by consulting, designing, and building web applications that optimize internal processes and scale with growth. From streamlining manual workflows to delivering robust digital tools that save time and money.
    </p>
    <p class="text-gray-900 dark:text-gray-400">
      Regardless if your company needs help with SEO, performance optimization, solutions consulting, building a full-fledged web application or just a simple website/landingpage, I can help you reach your goals.
    </p>
  </div>
</template>

<script setup>
useSeoMeta({
  title: "Steffen Svenningsen",
  description:
    "I'm Steffen, your friendly neighborhood web developer, solution architect and web specialist, based in Copenhagen, Denmark. I specialize in building web applications and sites using JavaScript, Vue, Laravel and Filament",
});
</script>
