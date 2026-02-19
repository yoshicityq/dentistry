<template>
  <div class="card">
    <img :src="newsItem.img" class="card-image" />
    <div class="card-info">
      <p class="card-date">{{ newsItem.date }}</p>
      <h3 class="card-title">{{ newsItem.title }}</h3>
      <p class="card-content">
        {{ newsItem.content }}
      </p>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  newsItem: {
    type: Object,
    required: true,
  },
});
</script>

<style scoped lang="scss">
.card {
  display: flex;
  flex-direction: column;
  gap: 40px;
}
.card-info {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.card-date {
  font-weight: 600;
  font-size: 14px;
  line-height: 170%;
  color: #b2a487;
}
.card-title {
  font-weight: 600;
  font-size: 20px;
  line-height: 140%;
  width: 318px;
  color: #2a2620;
}
.card-content {
  font-weight: 400;
  font-size: 16px;
  line-height: 170%;
  width: 332px;
  color: #5a5857a3;
  display: -webkit-box;
  -webkit-line-clamp: 2; /* максимум 2 строки */
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.card-image {
  width: 399px;
  height: 470px;
  border-radius: 12px;
}

@media (max-width: 1280px) {
  .card-image {
    width: 294px;
    height: 400px;
  }
  .card-info {
    gap: 5px;
  }
  .card-title {
    font-size: 17px;
    width: 219px;
  }
  .card-content {
    font-size: 15px;
    width: 272px;
  }
}
</style>
