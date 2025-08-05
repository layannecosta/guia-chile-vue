<template>
  <div class="city-info">
    <h2>Pontos de Interesse</h2>
    <CategoryFilter 
      :categories="categories" 
      @select-category="handleCategorySelect" 
    />
    <PoiList :pointsOfInterest="filteredPoints" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import CategoryFilter from './CategoryFilter.vue';
import PoiList from './PoiList.vue';

const props = defineProps({
  pointsOfInterest: {
    type: Array,
    required: true,
  },
});

const selectedCategory = ref('Todos');

const categories = computed(() => {
  const allCategories = props.pointsOfInterest.map(poi => poi.category);
  return ['Todos', ...new Set(allCategories)];
});

const filteredPoints = computed(() => {
  if (selectedCategory.value === 'Todos') {
    return props.pointsOfInterest;
  }
  return props.pointsOfInterest.filter(poi => poi.category === selectedCategory.value);
});

function handleCategorySelect(category) {
  selectedCategory.value = category;
}
</script>