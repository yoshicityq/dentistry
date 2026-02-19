// ...existing code...
<template>
  <div class="search-input">
    <IconsSeacrhIcon class="search-icon" @click="toggle" />
    <div class="input">
      <input
        ref="inputRef"
        :class="{ active: isExpanded }"
        v-if="isShown"
        type="text"
        :placeholder="isPlaceholderVisible ? 'Поиск на сайте' : ''"
        @transitionend="onTransitionEnd"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, watch, nextTick } from "vue";

const isShown = ref(false); // контролирует наличие input в DOM (скрывается после завершения анимации закрытия)
const isExpanded = ref(false); // контролирует состояние (круг / раскрыт)
const isPlaceholderVisible = ref(false);
const inputRef = ref(null);

async function toggle() {
  if (!isShown.value) {
    // показать кружок и затем расширить
    isShown.value = true;
    // дождаться рендера, затем запустить расширение и фокус
    await nextTick();
    // запускаем в следующем кадре чтобы transition сработал корректно
    requestAnimationFrame(() => {
      isExpanded.value = true;
    });
    await nextTick();
    inputRef.value?.focus();
  } else {
    // скрываем placeholder сразу при старте сворачивания
    isPlaceholderVisible.value = false;
    // начать сворачивание (элемент останется в DOM до transitionend)
    isExpanded.value = false;
  }
}

function onTransitionEnd(e) {
  // реагируем только на трансформацию (scaleX)
  if (e.propertyName !== "transform") return;
  if (isExpanded.value) {
    // завершилось расширение — показываем placeholder
    isPlaceholderVisible.value = true;
  } else {
    // завершилось сворачивание — полностью скрываем input
    isShown.value = false;
    isPlaceholderVisible.value = false;
  }
}

watch(isShown, (v) => {
  if (!v) {
    isPlaceholderVisible.value = false;
  }
});
</script>

<style scoped lang="scss">
.search-input {
  position: relative;
}
.search-icon {
  cursor: pointer;
}
.input {
  position: absolute;
  top: 50px;
  right: -140px;
  input {
    width: 300px;
    height: 50px;
    border-radius: 50%;
    border: 1.5px solid $border_helper;
    box-sizing: border-box;
    padding: 5px 10px;
    font-size: 17px;
    color: $text_header;

    transform-origin: center;
    /* стартовое состояние — круг */
    transform: scaleX(0.1667);
    transition: transform 0.5s ease, border-radius 0.5s ease;
  }

  input:focus {
    outline: none;
  }

  /* состояние раскрытого инпута — расширяется в обе стороны */
  input.active {
    transform: scaleX(1);
    border-radius: 15px;
  }
}
</style>
// ...existing code...
