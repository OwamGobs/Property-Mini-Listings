<template>
  <div id="app" class="app-shell">
    <Header :count="filteredProperties.length" />

    <section class="toolbar">
      <Search v-model="searchTerm" />
      <Sorting :value="sortOrder" @sortChange="sortOrder = $event" />
    </section>

    <section class="property-grid">
      <PropertyCards
        v-for="property in filteredProperties"
        :key="property.id"
        :property="property"
        @toggleFavourite="toggleFavourite"
      />

      <div v-if="filteredProperties.length === 0" class="empty-state">
        <p>No properties matched your search.</p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import Header from "./components/Header.vue";
import Search from "./components/Search.vue";
import Sorting from "./components/Sorting.vue";
import PropertyCards from "./components/PropertyCards.vue";

const properties = ref([
  {
    id: 1,
    title: "Modern Apartment",
    location: "Stellenbosch",
    price: 4200.0,
    type: "Apartment",
    image: "https://tse2.mm.bing.net/th/id/OIP.lgMUHYFubES35MWLtPOjlAHaFo?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: true,
    favourite: false,
  },
  {
    id: 2,
    title: "Family House",
    location: "Waterfront",
    price: 7800.0,
    type: "House",
    image: "https://tse4.mm.bing.net/th/id/OIP.vNfbfFT-sW6phIveuJTY2wHaE7?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: false,
    favourite: false,
  },
  {
    id: 3,
    title: "Luxury Villa",
    location: "Constantia",
    price: 7000.0,
    type: "Villa",
    image: "https://tse1.mm.bing.net/th/id/OIP.qQmRhIVyYAOncVqOgD-1MQHaE8?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: true,
    favourite: false,
  },
  {
    id: 4,
    title: "Beach Apartment",
    location: "Sea point",
    price: 5200.0,
    type: "Apartment",
    image: "https://tse4.mm.bing.net/th/id/OIP.caSyPcMKSMioY9xaRZq5jAHaE8?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: true,
    favourite: false,
  },
  {
    id: 5,
    title: "Urban Loft",
    location: "Camps Bay",
    price: 4650.0,
    type: "Loft",
    image: "https://img.freepik.com/premium-photo/urban-loft-living-room-with-exposed-brick-walls-leather-sectional_1029473-32920.jpg?w=996",
    available: true,
    favourite: false,
  },
  {
    id: 6,
    title: "Garden Townhouse",
    location: "Salt River",
    price: 3650.0,
    type: "Townhouse",
    image: "https://tse2.mm.bing.net/th/id/OIP.h1ysiAIjuigaQx8wBwNPnQHaLH?r=0&w=1000&h=1500&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: true,
    favourite: false,
  },
  {
    id: 7,
    title: "Sunset Penthouse",
    location: "Durbanville",
    price: 4950.0,
    type: "Penthouse",
    image: "https://tse4.mm.bing.net/th/id/OIP.RdFnFAmYcGkUFou23xOElAHaEJ?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: false,
    favourite: false,
  },
  {
    id: 8,
    title: "Coastal Cottage",
    location: "Knysna",
    price: 2950.0,
    type: "Cottage",
    image: "https://tse3.mm.bing.net/th/id/OIP.iR_sfZLrslY_CyJCJZnAnAHaJh?r=0&rs=1&pid=ImgDetMain&o=7&rm=3",
    available: true,
    favourite: false,
  },
]);

const searchTerm = ref("");
const sortOrder = ref("asc");

const filteredProperties = computed(() => {
  const query = searchTerm.value.toLowerCase().trim();

  const results = properties.value.filter((property) => {
    return (
      property.title.toLowerCase().includes(query) ||
      property.location.toLowerCase().includes(query)
    );
  });

  return results.sort((a, b) => {
    return sortOrder.value === "asc" ? a.price - b.price : b.price - a.price;
  });
});

function toggleFavourite(id) {
  const property = properties.value.find((item) => item.id === id);
  if (!property) return;
  property.favourite = !property.favourite;
}
</script>
