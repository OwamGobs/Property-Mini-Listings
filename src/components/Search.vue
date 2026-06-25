<template>
  <input
    class="search-input"
    type="text"
    placeholder="Search by title or location..."
    :value="props.modelValue"
    @input="onInput"
  />
</template>

<script setup>
const props = defineProps({
  modelValue: {
    type: String,
    default: "",
  },
});

const emit = defineEmits(["update:modelValue"]);

function onInput(event) {
  emit("update:modelValue", event.target.value);
}
</script>
