<template>
  <div class="poi-card">
    <img :src="poi.image" :alt="`Imagem de ${poi.name}`" class="poi-image" />
    <div class="poi-content">
      <h3>{{ poi.name }}</h3>
      <p>{{ poi.description }}</p>
      <div class="card-footer">
        <span class="poi-category">{{ poi.category }}</span>
        <a :href="poi.url" target="_blank" rel="noopener noreferrer" class="saiba-mais-btn">Saiba mais</a>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  poi: {
    type: Object,
    required: true,
  },
});
</script>