<script setup lang="ts">
  import { ref,onMounted } from 'vue';

  onMounted(async () => {
    const response = await fetch("http://localhost:5000")
    const data = await response.text()
    console.log(data)
  })
</script>

<template>
 <div class="container">
  <div class="row align-item-center">
    <div class="col-12 col-md-6">
      <h1>HELLO WORLD 1</h1>
    </div>

    <div class="col-12 col-md-6">
      <h1>HELLO WORLD 2</h1>
    </div>

    <button type="button" class="btn col-md-12 btn-primary">Primary Button</button>
  </div>
 </div>

</template>

<style scoped></style>
