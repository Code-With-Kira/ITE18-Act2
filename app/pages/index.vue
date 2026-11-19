<template>
  <section class="page-section">
    <div class="home-hero">
      <p class="eyebrow">Learning together</p>
      <h1 class="page-title">Every student has a story worth celebrating.</h1>
      <p class="page-description">
        Welcome to StudentInfo, a simple directory that introduces our students and
        highlights the community helping them grow.
      </p>
      <AppButton label="Meet our students" color="green" @click="navigateTo('/students')" />
    </div>

    <div class="card-grid">
      <InfoCard
        title="Our community"
        description="Get to know the people, programs, and ambitions that make our learning community unique."
      />
      <InfoCard
        title="Built for learning"
        description="This website demonstrates how reusable Vue components can present information consistently."
      />
      <InfoCard
        title="Demo Information"
        description="This website was created exclusively for ITE 18 Activity 2. All student profiles and information displayed are sample data for educational and demonstration purposes only."
      />
    </div>
  </section>
</template>

<script setup lang="ts">
useHead({ title: 'Home | StudentInfo' })
</script>
