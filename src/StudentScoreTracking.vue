<template>
    <div>
         <h1>Student score Tracking</h1>
        <h1>Total score is: {{ totalScore }}</h1>
        <h1>Average score is: {{ average }}</h1>
         <h1>examStatus of Mr Done is: {{ examStatus }}</h1>
    </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";
const studentName =ref("Mr Done");
const score =ref([
    {subject:"English", score: 50,},
    {subject:"Vue JS", score: 50,},
    {subject:"Laravel", score: 40,}
]);
const passMark  = ref(50);
const totalScore = computed(() => {
    let total = 0;
    score.value.forEach(item => {
        total += item.score;
    });
    return total;
})
const average = computed(() => {
    return totalScore.value === 0 ? 0 : totalScore.value / score.value.length;
})
const examStatus = computed(() => {
    if (passMark.value < average.value) {
        return "passed";
    }
    return "failed";
})

// watch(score, ()=>{
//     localStorage.setItem("score", JSON.stringify
//         (newScore)
//     )
// })

</script>

<style lang="scss" scoped>

</style>