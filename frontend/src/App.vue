<template>
  <ion-app>
    <ion-content>
      <AIVision />
    </ion-content>
  </ion-app>
</template>

<script lang="ts" setup>
  import { IonApp, IonContent } from '@ionic/vue';
  import AIVision from '@/components/AIVision.vue';
</script>

<style>
/* Global resets for high-end look */
html, body {
  margin: 0;
  padding: 0;
  background-color: #07070c;
  overflow: hidden;
  height: 100%;
}
</style>

