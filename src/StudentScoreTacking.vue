<template>
    <div>
        <h1>{{ StudentsName }}Score Tracking</h1>
        <p>Total Score is: {{ totalScore }}</p>
        <p>Average Score is: {{ average }}</p>
        <p>This student Mr.Sim: {{ examStatus }}</p>
    </div>
</template>

<script setup>
import { ref, computed ,watch } from 'vue'

const StudentsName = ref('Mr. Sim');

const score = ref([
    { subject: 'Math', score: 85 },
    { subject: 'English', score: 90 },
    { subject: 'Science', score: 78 },
    { subject: 'History', score: 92 },
    { subject: 'Art', score: 88 }
]);

const passMark = ref(50);

const totalScore = computed(() => {
    let total = 0;

    score.value.forEach((item) => {
        total += item.score;
    });

    return total;
})

const average = computed(() => {
    return totalScore.value === 0 ? 0 :totalScore.value / 
    score.value.length;
})

const examStatus = computed(() => {
    if (average.value >= passMark.value) {
        return 'Passed';
    } else {
        return 'Failed';
        }
});

watch(
  score,
  (newScores) => {
    localStorage.setItem(
      'studentData',
      JSON.stringify({
        studentName: StudentsName.value,
        scores: newScores,
      }),
    )
  },
  { deep: true, immediate: true },
)

</script>

<style scoped>
</style>