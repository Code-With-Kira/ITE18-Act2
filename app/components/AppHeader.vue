<template>
  <header class="site-header">
    <div class="site-header__inner">
      <NuxtLink class="site-brand" to="/" aria-label="StudentInfo home">
        <span class="site-brand__mark" aria-hidden="true">SI</span>
        <span>StudentInfo</span>
      </NuxtLink>
      <nav class="site-nav" aria-label="Main navigation">
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/students">Students</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>
      </nav>
    </div>
  </header>
</template>
<!-- adding logo code:

<template>
  <header class="site-header">
    <div class="site-header__inner">
      <NuxtLink class="site-brand" to="/" aria-label="StudentInfo home">
        <img
          src="/logo.png"
          alt="StudentInfo Logo"
          class="site-brand__logo"
        />
        <span>StudentInfo</span>
      </NuxtLink>

      <nav class="site-nav" aria-label="Main navigation">
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/students">Students</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.site-brand__logo {
  width: 40px;
  height: 40px;
  object-fit: contain;
}
</style> -->
