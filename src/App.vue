<script setup>
  import {ref} from 'vue'

  const second = ref(0)
  const minute = ref(0)
  const hour = ref(0)
  const day = ref(0)

  const countSecond = setInterval(() => {
    second.value++
    if(second.value === 5) {
      second.value = 0
      countMinute()
    }

    // console.log(second.value, minute.value, hour.value, day.value)
  }, 1000)

  const countMinute = () => {
    minute.value += 1
      if(minute.value === 5) {
        minute.value = 0
        countHour()
    }
  }
  const countHour = () => {
    hour.value += 1
      if(hour.value === 5) {
        day.value += 1
        hour.value = 0
    }
  }

</script>

<template>
  <h1 class="text-4xl font-bold text-blue-600">
    Tailwind v4 ishlayapti 🚀
  </h1>
</template>

<style scoped></style>
