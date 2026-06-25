<script setup>
const props = defineProps({
  value: {
    type: String,
    default: "asc",
  },
});

const emit = defineEmits(["sortChange"]);

function onChange(event) {
  emit("sortChange", event.target.value);
}
</script>

<template>
  <select class="sort-select" :value="value" @change="onChange">
    <option value="asc">Price: Low to High</option>
    <option value="desc">Price: High to Low</option>
  </select>
</template>
