<template>
  <div class="counter">
    <div class="glow-left"></div>
    <div class="glow-right"></div>

    <div class="Fetur">
      <img class="f-img" src="../../assets/svg/kl.svg" alt="We Have" />

      <div class="fu-con">
        <div class="rasm">
          <img src="../../assets/svg/yurak.svg" alt="" />
        </div>
        <p>Tasty</p>
        <span>We have the most delicious coffee</span>
      </div>

      <div class="fu-con">
        <div class="rasm">
          <img src="../../assets/svg/raketa.svg" alt="" />
        </div>
        <p>Fast</p>
        <span>Our cafe will serve you quickly</span>
      </div>

      <div class="fu-con">
        <div class="rasm">
          <img src="../../assets/svg/pull.svg" alt="" />
        </div>
        <p>Available</p>
        <span>Cafe will serve at the most pleasant prices</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
.counter {
  width: 100%;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 4rem;
  padding: 0 20px;

  .Fetur {
    display: flex;
    width: 1029px;
    height: 372px;
    background: linear-gradient(to right, #ffffff, #e5e5e5, #fbfbfb);
    border-radius: 46px;
    padding: 41px 78px;
    align-items: center;
    justify-content: center;
    gap: 128px;
    position: relative;
    z-index: 2;

    max-width: 100%;
    @media (max-width: 1100px) {
      gap: 40px;
      padding: 41px 30px;
      height: auto;
    }
  }
}

.fu-con {
  display: flex;
  flex-direction: column;
  gap: 4px;
  align-items: center;
  justify-content: center;
  flex: 1;

  p {
    font-family: Montserrat, sans-serif;
    font-weight: 500;
    font-size: 32px;
    color: #121517;
    line-height: 163%;
    letter-spacing: -2%;
  }

  span {
    font-family: Montserrat, sans-serif;
    font-weight: 400;
    font-size: 16px;
    color: #121517e5;
    text-align: center;
    line-height: 140%;
    letter-spacing: -2%;
    margin: 0;
  }
}

.rasm {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  background: linear-gradient(to right, #35c66b, #237249);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.f-img {
  position: absolute;
  top: -95px;
  left: -95px;
  z-index: 3;
}

/* CHAP TOMONDAGI NUR */
.glow-left {
  position: absolute;
  width: 450px;
  height: 450px;
  left: 5%;
  top: 50%;
  transform: translateY(-50%);
  background: radial-gradient(circle, rgba(35, 114, 73, 0.3) 0%, transparent 70%);
  filter: blur(100px);
  z-index: 1;
  pointer-events: none;
}

/* O'NG TOMONDAGI NUR */
.glow-right {
  position: absolute;
  width: 450px;
  height: 450px;
  right: 5%;
  top: 50%;
  transform: translateY(-50%);
  background: radial-gradient(circle, rgba(35, 114, 73, 0.3) 0%, transparent 70%);
  filter: blur(100px);
  z-index: 1;
  pointer-events: none;
}

@media (max-width: 428px) {
  .counter {
    margin-top: 2rem;
    padding: 0 16px;

    .Fetur {
      flex-direction: column;
      width: 100%;
      gap: 30px;
      padding: 30px 20px;
      border-radius: 30px;
    }
  }

  .fu-con {
    p {
      font-size: 24px;
    }

    span {
      font-size: 14px;
    }
  }

  .rasm {
    width: 100px;
    height: 100px;

    img {
      width: 40px;
      height: 40px;
    }
  }

  .f-img {
    width: 80px;
    top: -40px;
    left: -40px;
  }

  .glow-left,
  .glow-right {
    width: 200px;
    height: 200px;
  }
}
</style>
