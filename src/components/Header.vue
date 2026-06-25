<template>
  <header class="header">
    <div class="heading-group">
      <h1>Property Finder</h1>
      <h2 class="slogan">Find your perfect home with style and ease with Home and Beyond.</h2>
    </div>
    <p class="property-count">{{ count }} Properties Available</p>
  </header>
</template>

<script setup>
defineProps({
  count: Number,
});
</script>
