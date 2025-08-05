<template>
  <div class="category-filter">
    <button
      v-for="category in categories"
      :key="category"
      @click="$emit('select-category', category)"
      class="filter-button"
    >
      {{ category }}
    </button>
  </div>
</template>

<script setup>
defineProps({
  categories: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(['select-category']);
</script>