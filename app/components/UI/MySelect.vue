<template>
  <div
    class="select-wrapper"
    @mouseover="showModal = true"
    @mouseleave="showModal = false"
  >
    <div class="select">
      <button class="select-button">
        <slot></slot>
      </button>
      <IconsChevronIcon />
    </div>
    <ul v-if="showModal" class="list">
      <li v-for="service in optionsList" class="list-item">{{ service }}</li>
    </ul>
  </div>
</template>

<script setup>
let showModal = ref(false);
const props = defineProps({
  optionsList: {
    type: Array,
    required: true,
  },
});
</script>

<style scoped lang="scss">
.select-wrapper {
  position: relative;
  cursor: pointer;
  color: #474031;
}
.select-button {
  border: none;
  background: none;
  padding: 0;
  cursor: pointer;
  font-size: 15px;
  color: #474031;
}

.select-button:hover {
  color: #bfa88f;
}
.select {
  display: flex;
  align-items: center;
  gap: 5px;
}
.list {
  list-style: none;
  padding: 0;
  margin: 0;
  position: absolute;
  background-color: #ffffff;
  display: flex;
  flex-direction: column;
  border: 1px solid #bfa88f;
  font-size: 15px;
  font-weight: 600px;
  line-height: 100%;

  .list-item {
    padding: 10px 10px;
  }
}
.list-item:not(:last-child) {
  border-bottom: 1px solid #bfa88f;
}
.list-item:hover {
  background-color: #bfa88f;
  color: #ffffff;
}
</style>
