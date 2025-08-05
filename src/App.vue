<template>
  <div id="app">
    <Header />
    <main>
      <CityInfo :pointsOfInterest="pointsOfInterest" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import Header from './components/Header.vue';
import CityInfo from './components/CityInfo.vue';

const pointsOfInterest = ref([
  // Parques e Natureza
  { name: 'Parque Metropolitano de Santiago', category: 'Parques e Natureza', description: 'Abriga o famoso Cerro San Cristóbal e o Zoológico Nacional.', image: 'https://via.placeholder.com/400x200/52c67c/ffffff?text=Parque+Metropolitano', slug: 'parque-metropolitano-de-santiago', url: 'https://parquemet.cl/' },
  { name: 'Parque Forestal', category: 'Parques e Natureza', description: 'Um dos mais antigos parques de Santiago, com árvores centenárias.', image: 'https://via.placeholder.com/400x200/52c67c/ffffff?text=Parque+Forestal', slug: 'parque-forestal', url: 'https://www.santiagoturismo.cl/es/parque-forestal/' },
  { name: 'Cajón del Maipo', category: 'Parques e Natureza', description: 'Vale andino com paisagens deslumbrantes, ideal para ecoturismo.', image: 'https://via.placeholder.com/400x200/52c67c/ffffff?text=Cajón+del+Maipo', slug: 'cajon-del-maipo', url: 'https://www.chile.travel/pt/onde-ir/regiao-metropolitana/santiago-e-arredores/cajon-del-maipo/' },

  // Pontos Turísticos e Históricos
  { name: 'Palácio de La Moneda', category: 'Pontos Turísticos e Históricos', description: 'Sede do governo chileno e local de importantes eventos históricos.', image: 'https://via.placeholder.com/400x200/3498db/ffffff?text=La+Moneda', slug: 'palacio-de-la-moneda', url: 'http://visitasguiadas.presidencia.cl/' },
  { name: 'Plaza de Armas', category: 'Pontos Turísticos e Históricos', description: 'O coração histórico de Santiago, rodeada por edifícios emblemáticos.', image: 'https://via.placeholder.com/400x200/3498db/ffffff?text=Plaza+de+Armas', slug: 'plaza-de-armas', url: 'https://www.santiagoturismo.cl/es/plaza-de-armas/' },
  { name: 'Bairro Bellavista', category: 'Pontos Turísticos e Históricos', description: 'Conhecido por sua vida noturna vibrante, restaurantes e arte de rua.', image: 'https://via.placeholder.com/400x200/3498db/ffffff?text=Bairro+Bellavista', slug: 'bairro-bellavista', url: 'https://www.santiagoturismo.cl/es/barrio-bellavista/' },

  // Museus e Cultura
  { name: 'Museu de Arte Pré-Colombiana', category: 'Museus e Cultura', description: 'Um dos museus mais importantes, com artefatos de diversas culturas pré-colombianas.', image: 'https://via.placeholder.com/400x200/9b59b6/ffffff?text=Museu+Pré-Colombiano', slug: 'museu-de-arte-pre-colombiana', url: 'https://museo.precolombino.cl/' },
  { name: 'Museu Nacional de Belas Artes', category: 'Museus e Cultura', description: 'Localizado no Parque Forestal, abriga uma vasta coleção de arte chilena.', image: 'https://via.placeholder.com/400x200/9b59b6/ffffff?text=Museu+Belas+Artes', slug: 'museu-nacional-de-belas-artes', url: 'https://www.mnba.gob.cl/' },
  { name: 'Centro Cultural Gabriela Mistral (GAM)', category: 'Museus e Cultura', description: 'Um centro cultural dinâmico com exposições, teatro e música.', image: 'https://via.placeholder.com/400x200/9b59b6/ffffff?text=GAM', slug: 'centro-cultural-gabriela-mistral-gam', url: 'https://www.gam.cl/' },

  // Gastronomia e Mercados
  { name: 'Mercado Central', category: 'Gastronomia e Mercados', description: 'Famoso por seus restaurantes de frutos do mar e ambiente movimentado.', image: 'https://via.placeholder.com/400x200/e67e22/ffffff?text=Mercado+Central', slug: 'mercado-central', url: 'https://www.mercadocentral.cl/' },
  { name: 'Mercado Vega Central', category: 'Gastronomia e Mercados', description: 'Um mercado popular com uma variedade enorme de frutas, verduras e produtos locais.', image: 'https://via.placeholder.com/400x200/e67e22/ffffff?text=Mercado+Vega', slug: 'mercado-vega-central', url: 'https://www.santiagoturismo.cl/es/mercado-la-vega/' },
]);
</script>

ß