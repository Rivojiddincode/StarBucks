<template>
  <div class="hero">
    <div class="left">
      <h1>
        New Cafe <br />by
        <small>StarBucks</small>
      </h1>
      <span
        >Have time to buy the most harmonious drinks in the new Starbucks coffee and don't forget
        about the discount!</span
      >
      <div class="btn-content">
        <button class="btn1">Select a coffee</button>
        <button class="btn2">More</button>
      </div>
      <div class="inf">
        <div class="infc">
          <p>9k <strong>+</strong></p>
          <span>Premium <br />Users</span>
        </div>
        <div class="infc">
          <p>2k<strong>+</strong></p>
          <span>Happy <br />Customer</span>
        </div>
        <div class="infc">
          <p>28<strong>+</strong></p>
          <span>Awards <br />Winning</span>
        </div>
      </div>
    </div>
    <div class="right">
      <div class="glow-bg"></div>
      <img src="../../assets/svg/Group.svg" alt="Img" />
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
$green-dark: #237249;
$green-light: #35c66b;
.hero {
  display: flex;
  width: 100%;
  padding: 20px 130px;

  .left {
    display: flex;
    flex-direction: column;
    align-items: start;
    gap: 54px;

    h1 {
      font-family: Montserrat;
      font-weight: 800;
      font-style: ExtraBold;
      font-size: 80px;
      color: #ffffff;
      width: 550px;
      line-height: 109.00000000000001%;
      letter-spacing: -3%;
      filter: drop-shadow(0px 0px 30px rgba(53, 198, 107, 0.6));
    }
    span {
      font-family: Montserrat;
      font-weight: 400;
      font-style: Regular;
      font-size: 20px;
      width: 570px;
      color: #d9d9d9;
      line-height: 163%;
      letter-spacing: -2%;
    }
  }
}
small {
  background: linear-gradient(to top, $green-dark, $green-light);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
  line-height: 109.00000000000001%;
  letter-spacing: -3%;
}
.btn-content {
  display: flex;
  align-items: center;
  gap: 16.5px;
}
.btn1 {
  width: 333px;
  height: 74.5px;
  border: none;
  border-radius: 83px;
  background: linear-gradient(to right, #35c66b, #237249);
  font-family: Montserrat;
  font-weight: 639;
  font-style: SemiBold;
  font-size: 24px;
  color: #ffffff;
  cursor: pointer;
  line-height: 146%;
  letter-spacing: -2%;
}
.btn2 {
  width: 168px;
  height: 75px;
  border-radius: 83px;
  cursor: pointer;
  font-family: Montserrat, sans-serif;
  font-weight: 400;
  font-size: 24px;
  color: #d9d9d9;
  background-color: #121517;
  line-height: 146%;
  letter-spacing: -3%;
  border: 1px solid rgba(255, 255, 255, 0.08);
  outline: none;
  box-shadow:
    inset 1px 1.5px 2px 0px rgba(255, 255, 255, 0.2),
    0px 0px 25px 3px rgba(255, 255, 255, 0.04);
  transition: all 0.3s ease;
  &:hover {
    color: #ffffff;
    box-shadow:
      inset 1px 1.5px 2px 0px rgba(255, 255, 255, 0.35),
      0px 0px 30px 5px rgba(255, 255, 255, 0.07);
  }
}
.inf {
  display: flex;
  gap: 75px;
}
.infc > p {
  font-family: Montserrat;
  font-weight: 400;
  font-style: Regular;
  font-size: 62px;

  color: #ffffff;
}
.infc > p > strong {
  color: #237249;
  font-size: 30px;
}
.infc > span {
  font-family: Montserrat;
  font-weight: 400;
  font-style: Regular;
  font-size: 20px;
  color: #d9d9d9;
  line-height: 144%;
  letter-spacing: -2%;
}
.right {
  width: 65%;
  background-image: url(../../assets/svg/chiziq.svg);
  background-repeat: no-repeat;
  background-size: 100% 100%;
  background-position: center 150px;
  align-items: center;
  justify-content: center;

  img {
    margin-left: 200px;
    margin-top: -4rem;
    position: relative;
    z-index: 2;
  }
}
.glow-bg {
  position: absolute;
  width: 400px;
  height: 400px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.4), rgba(35, 114, 73, 0.5));
  border-radius: 50%;
  filter: blur(60px);
  margin-left: 350px;
  z-index: 1;
  pointer-events: none;
}

@media (max-width: 428px) {
  .hero {
    flex-direction: column;
    padding: 20px 16px;
    gap: 30px;

    .left {
      gap: 30px;
      width: 100%;

      h1 {
        width: 100%;
        font-size: 36px;
      }

      span {
        width: 100%;
        font-size: 16px;
      }
    }
  }

  .btn-content {
    flex-direction: column;
    width: 100%;
    gap: 12px;
  }

  .btn1, .btn2 {
    width: 100%;
  }

  .btn1 {
    height: 60px;
    font-size: 18px;
  }

  .btn2 {
    height: 55px;
    font-size: 18px;
  }

  .inf {
    gap: 24px;
    flex-wrap: wrap;
  }

  .infc > p {
    font-size: 40px;
  }

  .right {
    width: 100%;
    background-position: center;

    img {
      margin-left: 0;
      margin-top: 0;
      width: 100%;
    }
  }

  .glow-bg {
    width: 250px;
    height: 250px;
    margin-left: 0;
  }
}
</style>
