<template>
  <footer class="site-footer">
    <div class="site-footer__inner">
      <div>
        <p class="site-footer__name">StudentInfo</p>
        <p class="site-footer__copy">An Activity Demonstration in ITE18 for the use of personal reusable components</p>
      </div>
      <p class="site-footer__copy">&copy; {{ currentYear }} StudentInfo. All rights reserved.</p>
    </div>
  </footer>
</template>

<script setup lang="ts">
const currentYear = new Date().getFullYear()
</script>
