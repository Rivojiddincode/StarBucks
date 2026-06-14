<template>
  <div class="Product">
    <div class="product-nmae">
      <div class="nemss">
        <p>
          New Our <br>
          <span class="ols">Products</span>
        </p>
      </div>
      <p class="dfr">
        Have time to buy the most harmonious drinks in the new Starbucks coffee and don't forget
        about the discount! Starbucks coffee and don't forget about the discount!
      </p>
    </div>

    <div class="slider-wrapper">
      <div class="product-cart" ref="cartContainer">
        <div v-for="(item, index) in products" :key="index" class="card-item">
          <div class="card-glow-bg"></div>
          
          <div class="card-image-placeholder">
            <div class="green-circle"></div>
            <!-- MANA SHU YERGA RASM TEGI QO'SHILDI -->
            <img :src="item.image" :alt="item.name" class="product-img" />
          </div>

          <h3 class="card-title">{{ item.name }}</h3>
          <p class="card-desc">Our cafe will serve you quickly</p>
          
          <div class="card-footer">
            <span class="card-price">{{ item.price }}</span>
            <span class="card-volume">{{ item.volume }}</span>
          </div>

          <button class="buy-btn">Buy Product</button>
        </div>
      </div>

      <button class="arrow-btn" @click="scrollRight">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://w3.org">
          <path d="M5 12H19M19 12L12 5M19 12L12 19" stroke="#35c66b" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>
  </div>
</template>

<script>
import bq from "../../assets/png/bq.png"
import jg from "../../assets/png/jg.png"
import ya from "../../assets/png/ya.png"
export default {
  data() {
    return {
      products: [
        { name: 'Fast', price: '7,45$', volume: '330 ml', image: jg },
        { name: 'Fast', price: '7,45$', volume: '330 ml', image: bq },
        { name: 'Cappuccino', price: '7,45$', volume: '330 ml', image: jg },
        { name: 'Latte', price: '7,45$', volume: '330 ml', image: bq },
        { name: 'Espresso', price: '7,45$', volume: '330 ml', image: ya }
      ]
    }
  },
  methods: {
    scrollRight() {
      const container = this.$refs.cartContainer;
      container.scrollBy({ left: 330, behavior: 'smooth' });
    }
  }
}
</script>

<style lang="scss" scoped>
$green-dark: #237249;
$green-light: #35c66b;

.Product {
  display: flex;
  width: 100%;
  flex-direction: column;
  gap: 54px;
}

.product-nmae {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 130px;
  gap: 360px;
}

.nemss > p {
  font-family: Montserrat, sans-serif;
  font-weight: 800;
  font-size: 80px;
  color: #ffff;
  line-height: 109%;
  letter-spacing: -3%;
  filter: drop-shadow(0px 0px 30px rgba(53, 198, 107, 0.6));
  margin: 0;
}

.ols {
  background: linear-gradient(to top, $green-dark, $green-light);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
  line-height: 109%;
  letter-spacing: -3%;
}

.product-nmae > .dfr {
  font-family: Montserrat, sans-serif;
  font-weight: 400;
  font-size: 20px;
  color: #d9d9dd;
  line-height: 163%;
  letter-spacing: -2%;
  width: 444px;
  margin: 0;
}

.slider-wrapper {
  position: relative;
  width: 100%;
  padding-left: 130px;
  display: flex;
  align-items: center;
}

.product-cart {
  display: flex;
  gap: 44px;
  overflow-x: auto;
  width: calc(100% - 150px);
  scroll-behavior: smooth;
  padding: 30px 10px 40px 0;

  &::-webkit-scrollbar {
    display: none;
  }
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.card-item {
  width: 294px;
  height: 540px;
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 46px;
  padding: 40px 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
  position: relative;
  transition: all 0.4s ease;

  .card-glow-bg {
    position: absolute;
    width: 200px;
    height: 200px;
    top: 35%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: radial-gradient(circle, rgba(35, 114, 73, 0.4) 0%, transparent 70%);
    filter: blur(40px);
    z-index: 1;
    opacity: 0.5;
    transition: all 0.4s ease;
    pointer-events: none;
  }

  &:hover {
    border-color: $green-light;
    box-shadow: inset 0px 0px 20px rgba(53, 198, 107, 0.2);
    transform: translateY(-5px);

    .card-glow-bg {
      opacity: 1;
      width: 240px;
      height: 240px;
      filter: blur(35px);
    }
  }
}

.card-image-placeholder {
  position: relative;
  width: 100%;
  height: 220px;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 20px;
  z-index: 2;

  .green-circle {
    position: absolute;
    width: 154px;
    height: 154px;
    background: linear-gradient(135deg, $green-light, $green-dark);
    border-radius: 50%;
    z-index: 1;
  }

  .product-img {
    position: relative;
    z-index: 2;
    max-height: 280px;
    object-fit: contain;
  }
}

.card-title {
  font-family: Montserrat, sans-serif;
  font-weight: 500;
  font-size: 32px;
  color: #ffffff;
  margin: 0 0 10px 0;
  position: relative;
  z-index: 2;
}

.card-desc {
  font-family: Montserrat, sans-serif;
  font-weight: 400;
  font-size: 16px;
  color: #92979e;
  text-align: center;
  line-height: 140%;
  margin: 0 0 30px 0;
  width: 100%;
  position: relative;
  z-index: 2;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  width: 100%;
  align-items: center;
  margin-bottom: 30px;
  position: relative;
  z-index: 2;

  .card-price {
    font-family: Montserrat, sans-serif;
    font-weight: 700;
    font-size: 32px;
    color: #ffffff;
  }

  .card-volume {
    font-family: Montserrat, sans-serif;
    font-weight: 400;
    font-size: 18px;
    color: #6a6f76;
  }
}

.buy-btn {
  width: 100%;
  height: 76px;
  background: linear-gradient(to right, $green-dark, $green-light);
  border: none;
  border-radius: 50px;
  color: #ffffff;
  font-family: Montserrat, sans-serif;
  font-weight: 600;
  font-size: 18px;
  cursor: pointer;
  position: relative;
  z-index: 2;
  transition: all 0.3s ease;

  &:hover {
    box-shadow: 0px 4px 20px rgba(53, 198, 107, 0.5);
    background: linear-gradient(to right, #2b8c5a, #41e27d);
  }
}

.arrow-btn {
  width: 75px;
  height: 75px;
  border: 1px solid rgba(53, 198, 107, 0.4);
  border-radius: 50%;
  background: transparent;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  margin-left: 40px;
  transition: all 0.3s ease;
  flex-shrink: 0;

  &:hover {
    background: rgba(53, 198, 107, 0.1);
    border-color: $green-light;
    box-shadow: 0px 0px 20px rgba(53, 198, 107, 0.3);
  }

  svg path {
    transition: stroke 0.3s ease;
  }

  &:hover svg path {
    stroke: #ffffff;
  }
}

@media (max-width: 428px) {
  .product-nmae {
    flex-direction: column;
    align-items: flex-start;
    padding: 0 16px;
    gap: 20px;
  }

  .nemss > p {
    font-size: 36px;
  }

  .product-nmae > .dfr {
    width: 100%;
    font-size: 16px;
  }

  .slider-wrapper {
    padding-left: 16px;
  }

  .product-cart {
    width: calc(100% - 30px);
    gap: 16px;
  }

  .card-item {
    width: 220px;
    height: 460px;
    padding: 24px 18px;
    border-radius: 30px;
  }

  .card-image-placeholder {
    height: 160px;

    .green-circle {
      width: 110px;
      height: 110px;
    }
  }

  .card-title {
    font-size: 24px;
  }

  .card-footer .card-price {
    font-size: 24px;
  }

  .arrow-btn {
    width: 50px;
    height: 50px;
    margin-left: 16px;
  }
}
</style>
