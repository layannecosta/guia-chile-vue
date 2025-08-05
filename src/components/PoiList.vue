<template>
  <div class="poi-list">
    <PoiCard
      v-for="poi in pointsOfInterest"
      :key="poi.name"
      :poi="poi"
    />
  </div>
</template>

<script setup>
import PoiCard from './PoiCard.vue';

defineProps({
  pointsOfInterest: {
    type: Array,
    required: true,
  },
});
</script>
