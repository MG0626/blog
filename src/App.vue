<script setup lang="ts"></script>

<template>
  <h1 class="text-3xl font-bold underline">Hello world!</h1>

  <div class="flex">
    <div class="flex-none w-14 ...">01</div>
    <div class="flex-initial w-64 ...">02</div>
    <div class="flex-initial w-32 ...">03</div>
  </div>

  <n-space>
    <n-button>Default</n-button>
    <n-button type="tertiary"> Tertiary </n-button>
    <n-button type="primary"> Primary </n-button>
    <n-button type="info"> Info </n-button>
    <n-button type="success"> Success </n-button>
    <n-button type="warning"> Warning </n-button>
    <n-button type="error"> Error </n-button>
  </n-space>
</template>

<style scoped></style>
