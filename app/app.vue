<template>
  <div class="page">
    <header class="header">
      <div class="header-helpers">
        <figure>
          <IconsGlassesIcon />
          <figcaption>Версия для слабовидящих</figcaption>
        </figure>
        <figure>
          <IconsMaxIcon />
          <figcaption>Канал - Max</figcaption>
        </figure>
      </div>
      <div class="header-navigation">
        <figure>
          <img :src="logoSource" />
        </figure>
        <UIMySelect :options-list="services">Услуги</UIMySelect>
        <nav>
          <ul>
            <li>
              <UIMySelect :options-list="aboutDentistry">О клинике</UIMySelect>
            </li>
            <li>Команда</li>
            <li>Цены</li>
            <li>Результат работ</li>
            <li>Акции</li>
            <li>Контакты</li>
          </ul>
        </nav>
        <div class="more-info">
          <p>+7(423)265-89-50</p>
          <div class="line"></div>
          <UIMySearchInput />
          <UIMyButton color="primary" :left-icon="LetterIcon"
            >Записаться</UIMyButton
          >
        </div>
      </div>
    </header>

    <main>
      <section class="sec">
        <div class="sec-title">
          <h2>Наши ценности</h2>
        </div>

        <div class="values">
          <div>
            <div class="value-wrapper">
              <div class="values-item left-item">
                <p class="value-number">01</p>
                <div class="value-content">
                  <h3>Стандарты сервиса</h3>
                  <p>
                    Каждый пациент достоин особого отношения к нему, вправе
                    расчитывать на лечение у лучших докторов с применением
                    новейших технологий и передовых методик
                  </p>
                </div>
              </div>
              <figure>
                <img src="/images/diamond.png" alt="" />
              </figure>
            </div>
            <div class="value-wrapper">
              <div class="values-item left-item">
                <p class="value-number">02</p>
                <div class="value-content">
                  <h3>Квалифицированные доктора</h3>
                  <p>
                    Каждый пациент достоин особого отношения к нему, вправе
                    расчитывать на лечение у лучших докторов с применением
                    новейших технологий и передовых методик
                  </p>
                </div>
              </div>
              <figure>
                <img src="/images/tooth.png" alt="" />
              </figure>
            </div>
          </div>

          <div>
            <div class="value-wrapper right-item">
              <div class="values-item">
                <p class="value-number">03</p>
                <div class="value-content">
                  <h3>Современные технологии</h3>
                  <p>
                    Каждый пациент достоин особого отношения к нему, вправе
                    расчитывать на лечение у лучших докторов с применением
                    новейших технологий и передовых методик
                  </p>
                </div>
              </div>
              <figure>
                <img src="/images/micro.png" alt="" />
              </figure>
            </div>

            <div class="value-wrapper right-item">
              <div class="values-item">
                <p class="value-number">04</p>
                <div class="value-content">
                  <h3>Забота о детях</h3>
                  <p>
                    Каждый пациент достоин особого отношения к нему, вправе
                    расчитывать на лечение у лучших докторов с применением
                    новейших технологий и передовых методик
                  </p>
                </div>
              </div>
              <figure>
                <img src="/images/bear.png" alt="" />
              </figure>
            </div>
          </div>
        </div>
      </section>
      <section class="sec">
        <div class="sec-title">
          <h2>Новости и блог</h2>
        </div>

        <div id="carousel" class="carousel">
          <button
            v-if="!isVisibleAll && isVisibleLeftBtn"
            class="paginate-btn paginate-btn__left"
            @click="moveLeft()"
          >
            <ChevronIcon class="chevron-left" />
          </button>
          <div
            class="card-list"
            :class="{ 'card-list__visible': isVisibleAll }"
          >
            <ul ref="list" class="list">
              <li v-for="newsItem in news" class="card-item">
                <NewsCard :news-item="newsItem" />
              </li>
            </ul>
          </div>
          <button
            v-if="!isVisibleAll && isVisibleRightBtn"
            class="paginate-btn paginate-btn__right"
            @click="moveRight()"
          >
            <ChevronIcon class="chevron-right" />
          </button>
        </div>

        <UIMyButton color="primary" class="all_news" @click="showAll()">
          {{ allNewsBtnText
          }}<span v-if="!isVisibleAll">({{ news.length }})</span>
        </UIMyButton>
      </section>
    </main>

    <footer class="footer">
      <div class="footer-header">
        <h2>Запишитесь к нам на прием</h2>
        <p>
          Просто свяжитесь с нашим администратором. Он быстро предоставит вам
          все необходимые данные и ответит на ваши вопросы.
        </p>
      </div>
      <div class="footer-body">
        <div class="user-info">
          <div class="user-data">
            <label for="">Имя</label>
            <input
              v-model="name"
              v-bind="nameAttrs"
              type="text"
              placeholder="Ваше имя"
            />
            <span v-if="errors.name" class="error">{{ errors.name }}</span>
          </div>
          <div class="user-data">
            <label for="">Номер</label>
            <input
              v-model="phone"
              v-bind="phoneAttrs"
              type="text"
              placeholder="Ваш номер"
            />
            <span v-if="errors.phone" class="error">{{ errors.phone }}</span>
          </div>
          <div class="user-data">
            <label for="">Почта</label>
            <input
              v-model="email"
              v-bind="emailAttrs"
              type="email"
              placeholder="E-mail"
            />
            <span v-if="errors.email" class="error">{{ errors.email }}</span>
          </div>
        </div>
        <div class="user-data">
          <label for="">Комментарий</label>
          <input type="text" placeholder="Сообщение" />
        </div>
        <div class="form-submition">
          <UIMyButton color="secondary">Отправить заявку</UIMyButton>
          <div class="check-approval">
            <input type="checkbox" id="check" />
            <p>
              Заполняя и отправляя данную форму я соглашаюсь на обработку
              персональных данных в соответствии с
              <span>политикой конфиденциальности сервиса</span>
            </p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { useForm, validate } from "vee-validate";
import ChevronIcon from "./components/icons/ChevronIcon.vue";
import LetterIcon from "./components/icons/LetterIcon.vue";
import * as yup from "yup";
import { news, services, aboutDentistry } from "./data";

let logoSource = computed(() => {
  if (window.innerWidth <= 1280) {
    return "/images/logo_compact.png";
  } else {
    return "/images/logo.png";
  }
});
// Validation
const schema = yup.object({
  name: yup
    .string()
    .matches(/^[А-Яа-яA-Za-z ]*$/, "Имя должно содержать только буквы")
    .required("Имя обязательно"),
  phone: yup
    .string()
    .required("Номер телефона обязателен")
    .matches(
      /^(\+7|8)?[\s-]?(\(?\d{3}\)?)[\s-]?[\d\s-]{7,10}$/,
      "Некорректный номер телефона"
    ),
  email: yup.string().email("Некорректный email").required("Email обязателен"),
});
const { values, errors, defineField } = useForm({
  validationSchema: schema,
});
const [name, nameAttrs] = defineField("name", { validateOnValueUpdate: false });
const [phone, phoneAttrs] = defineField("phone", {
  validateOnValueUpdate: false,
});
const [email, emailAttrs] = defineField("email", {
  validateOnValueUpdate: false,
});

//Carousel
const isVisibleAll = ref(false);
const allNewsBtnText = ref("Вcе публикации");

const visibleCardsCount = 4;
const position = ref(0);
const cardWidth = ref(0);
const list = ref(null);

function getListGap(el) {
  if (!el) return 0;
  const s = getComputedStyle(el);
  // поддерживаем разные свойства: gap, columnGap
  const gap = parseFloat(s.gap || s.columnGap || 0) || 0;
  return gap;
}

function updateMeasurements() {
  if (!list.value) return;
  const first = list.value.querySelector(".card-item");
  if (!first) return;

  const listGap = getListGap(list.value);

  const itemStyle = getComputedStyle(first);
  const marginRight = parseFloat(itemStyle.marginRight) || 0;
  const marginLeft = parseFloat(itemStyle.marginLeft) || 0;

  // берем реальную горизонтальную "пустоту" между элементами:
  // если на контейнере задан gap — используем его, иначе суммируем маргины
  const horizontalSpacing = Math.max(listGap, marginLeft + marginRight, 0);

  cardWidth.value = Math.round(first.offsetWidth + horizontalSpacing);

  // ограничение максимально возможного сдвига (в пикселях)
  const maxShift = Math.max(
    0,
    (news.length - visibleCardsCount) * cardWidth.value
  );
  if (-position.value > maxShift) position.value = -maxShift;

  // применяем текущий сдвиг
  list.value.style.transform = `translateX(${position.value}px)`;
}

onMounted(() => {
  nextTick(updateMeasurements);
  window.addEventListener("resize", updateMeasurements);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", updateMeasurements);
});

let isVisibleLeftBtn = ref(false);
let isVisibleRightBtn = ref(true);
function moveLeft() {
  if (!list.value || !cardWidth.value) return;
  position.value += cardWidth.value * visibleCardsCount;
  if (position.value > 0) {
    position.value = 0;
    isVisibleLeftBtn.value = false;
  }
  isVisibleRightBtn.value = true;
  list.value.style.transform = `translateX(${position.value}px)`;
}

function moveRight() {
  if (!list.value || !cardWidth.value) return;
  const items = list.value.querySelectorAll(".card-item");
  const maxShift = Math.max(
    0,
    (items.length - visibleCardsCount) * cardWidth.value
  );

  position.value -= cardWidth.value * visibleCardsCount;
  if (-position.value > maxShift) {
    position.value = -maxShift;
    isVisibleRightBtn.value = false;
  }
  isVisibleLeftBtn.value = true;
  list.value.style.transform = `translateX(${position.value}px)`;
}

function showAll() {
  isVisibleAll.value = !isVisibleAll.value;
  allNewsBtnText.value = isVisibleAll.value ? "Спрятать" : "Все публикации";
  // при показе всех возвращаем в начало
  if (isVisibleAll.value && list.value) {
    position.value = 0;
    list.value.style.marginLeft = "0px";
  } else {
    nextTick(updateMeasurements);
  }
}
</script>

<style scoped lang="scss">
.header {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.header-helpers {
  display: flex;
  justify-content: space-between;
  color: $text_helpers;
  font-size: 13px;
  font-weight: 600;
  padding: 14px 150px;
  width: 100%;
  figure {
    display: flex;
    gap: 8px;
    align-items: center;
    cursor: pointer;
  }
}

.header-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 29px 150px;
  border: 1px solid $border_header;
  border-bottom-left-radius: 12px;
  border-bottom-right-radius: 12px;
  color: $text_header;
  font-size: 15px;
  font-weight: 600px;
  line-height: 100%;
  ul {
    display: flex;
    list-style: none;
    gap: 28px;
    align-items: center;
    li {
      cursor: pointer;
    }
    li:hover {
      color: $text_header__hover;
    }
  }
}

.more-info {
  display: flex;
  gap: 26px;
  align-items: center;
  .line {
    height: 6px;
    border: 1px solid $border_helper;
  }
}
.sec {
  margin-top: 125px;
  display: flex;
  flex-direction: column;
  .sec-title {
    margin-left: 148px;
    margin-bottom: 60px;

    font-weight: 600;

    font-size: 46px;

    line-height: 126%;
  }
}

.value-wrapper {
  display: flex;
  align-items: center;
  border-bottom: 1px solid $border_values;
  border-top: 1px solid $border_values;
}
.values-item {
  display: flex;
}

.value-number {
  font-size: 18px;
  font-weight: 600;
  line-height: 100%;
  color: $text_values_number;
  margin-right: 69px;
  margin-top: 5px;
}
.value-content {
  display: flex;
  flex-direction: column;
  gap: 25px;
  margin-right: 46px;
  h3 {
    font-size: 24px;
    font-weight: 600;
    line-height: 126%;
    color: $text_values_h;
  }
  p {
    font-weight: 400;
    font-size: 15px;
    line-height: 170%;
    color: $text_values_p;
    display: -webkit-box;
    -webkit-line-clamp: 4; /* максимум 4 строки */
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
}
.left-item {
  padding-left: 150px;
}
.right-item {
  padding-right: 150px;
  padding-left: 74px;
  border-left: 1px solid $border_values;
}
.values {
  display: flex;
}
.carousel {
  padding: 0 150px;
  position: relative;
  display: flex;
  justify-content: center;
}
.card-list {
  width: 1628px;
  overflow: hidden;
  ul {
    list-style-type: none;
    display: flex;
    gap: 8px;
    width: 9999px;
    transition: 0.4s;
    li {
      display: inline-block;
    }
  }
}
.card-list__visible {
  overflow: visible;

  ul {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    max-width: 100%;
  }
}
.paginate-btn {
  width: 65px;
  height: 65px;
  border-radius: 50%;
  border: 1px solid $border_btn_paginate;
  background-color: $bg_btn_paginate;
  position: absolute;
  cursor: pointer;
  z-index: 11;
}
.paginate-btn__left {
  top: 30%;
  left: 6.5%;
}
.chevron-left {
  transform: rotate(90deg);
}
.paginate-btn__right {
  top: 30%;
  right: 7%;
}
.chevron-right {
  transform: rotate(-90deg);
}
.all_news {
  align-self: center;
  margin-top: 70px;
  span {
    color: $text_header__hover;
  }
}
.footer {
  margin-top: 125px;
  background-image: url("/images/footer_bg.png");
  width: 100%;
  height: 638px;
  padding: 150px;
  display: flex;
  justify-content: space-between;
}

.footer-header {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  h2 {
    color: #ffffff;
    font-size: 46px;
    font-weight: 600;
    line-height: 140%;
    width: 454px;
  }
  p {
    color: $text_footer__secondary;
    width: 399px;
    font-weight: 500;
    font-size: 16px;
    line-height: 170%;
  }
}

.user-info {
  display: flex;
  gap: 10px;
  width: 100%;
  margin-bottom: 46px;
}
.user-data {
  display: flex;
  flex-direction: column;
  width: 100%;
  label {
    color: $text_footer_label;
    font-size: 14px;
    font-weight: 500;
    line-height: 126%;
  }
  input {
    background: none;
    border: none;
    border-bottom: 1px solid $border_footer_input;
    color: #ffffff;
    font-size: 16px;
    line-height: 126%;
    font-weight: 500;
    padding-bottom: 22px;
    margin-top: 10px;
  }
  input::placeholder {
    color: #ffffff;
  }
  input:focus {
    outline: none;
    border-bottom: 1px solid #ffffff;
  }
}

.form-submition {
  display: flex;
  gap: 45px;
  margin-top: 54px;
}

.error {
  color: red;
  font-size: 14px;
  margin-top: 5px;
}

.check-approval {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  p {
    color: $text_footer__check;
    font-size: 14px;
    font-weight: 400;
    line-height: 22px;
    width: 447px;
    text-align: start;
    span {
      text-decoration: underline;
    }
  }
  input {
    margin-top: 4px;
  }
}

@media (max-width: 1280px) {
  .header-helpers {
    padding: 14px 40px;
  }

  .header-navigation {
    font-size: 14px;
    padding: 24px 40px 26px 40px;
  }
  .more-info {
    gap: 18px;
  }
  .sec {
    margin-top: 75px;
    .sec-title {
      margin-left: 40px;
      margin-bottom: 25px;
      font-size: 40px;
    }
  }
  .value-number {
    margin-right: 50px;
    margin-top: 5px;
  }
  .value-content {
    gap: 15px;
    margin-right: 0px;
    h3 {
      font-size: 20px;
    }
  }
  .left-item {
    padding-left: 40px;
  }
  .right-item {
    padding-right: 40px;
    padding-left: 40px;
  }
  .carousel {
    padding: 0 40px;
  }
  .card-list {
    width: 1208px;
  }
  .paginate-btn__left {
    left: 0.5%;
  }
  .paginate-btn__right {
    right: 0.5%;
  }
  .all_news {
    margin-top: 50px;
  }
  .footer {
    margin-top: 109px;
    background-image: url("/images/footer_bg_2.png");
    padding: 130px 40px;
  }

  .footer-header {
    h2 {
      font-size: 40px;
      width: 340px;
    }
    p {
      font-size: 15px;
    }
  }

  .user-info {
    margin-bottom: 40px;
  }

  .form-submition {
    display: flex;
    gap: 45px;
    margin-top: 54px;
  }

  .error {
    color: red;
    font-size: 13px;
    margin-top: 5px;
  }

  .check-approval {
    p {
      font-size: 13px;
      width: 333px;
    }
  }
}

@media (max-width: 768px) {
}

@media (max-width: 375) {
}
</style>
