<script setup>
const props = defineProps({
  property: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["toggleFavourite"]);

function toggle() {
  emit("toggleFavourite", props.property.id);
}
</script>

<template>
  <article class="property-card">
    <span v-if="!props.property.available" class="badge">Not Available</span>
    <img :src="props.property.image" :alt="props.property.title" />

    <div class="card-content">
      <div>
        <h3>{{ props.property.title }}</h3>
        <p class="meta">
          {{ props.property.location }} · {{ props.property.type }}
        </p>
      </div>

      <p class="price">R{{ props.property.price.toLocaleString() }}</p>
      <button type="button" @click="toggle">
        {{ props.property.favourite ? "★ Bookmarked" : "☆ Bookmark" }}
      </button>
    </div>
  </article>
</template>
