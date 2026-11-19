<template>
  <section class="page-section">
    <p class="eyebrow">Our community</p>
    <h1 class="page-title">Meet our students</h1>
    <p class="page-description">
      Every card is powered by the same reusable component and its own student information.
    </p>

    <div class="card-grid">
      <StudentCard
        v-for="student in students"
        :key="student.studentId"
        :name="student.name"
        :student-id="student.studentId"
        :course="student.course"
        :year-level="student.yearLevel"
        :image="student.image"
      />
    </div>
  </section>
</template>

<script setup lang="ts">
useHead({ title: 'Students | StudentInfo' })

const students = [
  {
    name: 'Alex Johnson',
    studentId: '2026-001',
    course: 'BS Information Technology',
    yearLevel: '3rd Year',
    image: 'https://i.pravatar.cc/300?img=12',
  },
  {
    name: 'Maria Santos',
    studentId: '2026-002',
    course: 'BS Computer Science',
    yearLevel: '2nd Year',
    image: 'https://i.pravatar.cc/300?img=47',
  },
  {
    name: 'John Reyes',
    studentId: '2026-003',
    course: 'BS Information Technology',
    yearLevel: '1st Year',
    image: 'https://i.pravatar.cc/300?img=13',
  },
]
</script>
