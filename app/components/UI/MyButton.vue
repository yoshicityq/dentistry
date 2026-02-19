<template>
  <button class="my-button" :class="props.color">
    <component :is="props.leftIcon" />
    <slot></slot>
  </button>
</template>

<script setup>
const props = defineProps({
  color: {
    type: String,
    default: () => "primary",
  },
  leftIcon: {
    type: Object,
    required: false,
  },
});
</script>

<style scoped lang="scss">
.my-button {
  border-radius: 60px;
  padding: 21px 34px;
  display: flex;
  gap: 6px;
  align-items: center;
  cursor: pointer;
}

.primary {
  border: 1px solid #5d484224;
  background-color: #544b46;
  color: #ffffff;
}
.secondary {
  border: 1px solid #bfa88f;
  background-color: #ffffff;
  color: #544b46;
}
</style>
