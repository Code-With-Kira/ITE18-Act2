<template>
  <section class="page-section">
    <p class="eyebrow">About the project</p>
    <h1 class="page-title">A small website with reusable building blocks.</h1>
    <p class="page-description">
      StudentInfo introduces a student community through a clear, welcoming interface.
      It is built with Nuxt and Vue to demonstrate component-based development and
      passing data through props.
    </p>

    <div class="card-grid">
      <InfoCard
        title="Our purpose"
        description="Make it easy to learn about students and the programs they are pursuing."
      />
      <InfoCard
        title="Reusable by design"
        description="Shared headers, footers, cards, and buttons keep the experience consistent across pages."
      />
      <InfoCard
        title="Academic Demonstration"
        description="This website was developed exclusively for ITE 18 Activity 2 to demonstrate reusable Vue components and props. All student information and content displayed are for demonstration purposes only and do not represent actual student records."
      />
    </div>
  </section>
</template>

<script setup lang="ts">
useHead({ title: 'About | StudentInfo' })
</script>
