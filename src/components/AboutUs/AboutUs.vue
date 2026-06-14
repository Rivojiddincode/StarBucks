<template>
  <div class="aboutUs">
    <div class="about-left">
      <div class="zz-left"></div>
      <img src="../../assets//svg/ab.svg" alt="" />
    </div>
    <div class="about-right">
      <h4>
        We make
        <small class="exs">delicious</small>
      </h4>
      <p>
        Only in 2021 we have made more than 100,000 orders for you, your loved ones, all of you, and
        in 2022 we are ready to destroy the market
      </p>
      <div class="play">
        <button>>> Cooking Process</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
$green-dark: #237249;
$green-light: #35c66b;
.aboutUs {
  display: flex;
  width: 100%;
  gap: 270px;
  padding: 100px 92px;
}
.about-left {
  width: 50%;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.about-left > img {
  position: relative;
  z-index: 2;
  width: 100%;
  height: auto;
}
.zz-left {
  position: absolute;
  width: 500px;
  height: 500px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 0.35) 0%,
    rgba(35, 114, 73, 0.45) 100%
  );
  border-radius: 50%;
  filter: blur(80px);
  z-index: 1;
  pointer-events: none;
}
.about-right {
  display: flex;
  flex-direction: column;
  gap: 63px;
  background-image: url(../../assets/svg/chiziq.svg);
  background-size: 100% 100%;
  background-position: center 200px;
  align-items: start;
  justify-content: center;
  width: 50%;
  h4 {
    font-family: Montserrat, sans-serif;
    font-weight: 800;
    font-size: 80px;
    color: #ffffff;
    line-height: 109%;
    letter-spacing: -3%;
    filter: drop-shadow(0px 0px 30px rgba(53, 198, 107, 0.6));
  }
  p {
    font-family: Montserrat, sans-serif;
    font-weight: 400;
    font-size: 20px;
    color: #d9d9d9;
    width: 457px;
    line-height: 163%;
    letter-spacing: -2%;
  }
}
.exs {
  background: linear-gradient(to top, $green-dark, $green-light);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
  line-height: 109%;
  letter-spacing: -3%;
}
.play {
  width: 447px;
  height: 275px;
  background-image: url(../../assets/svg/br.svg);
  display: flex;
  align-items: center;
  justify-content: center;

  button {
    width: 326px;
    height: 75px;
    border-radius: 83px;
    cursor: pointer;
    background: linear-gradient(to right, #35c66b, #237249);
    font-family: Montserrat, sans-serif;
    font-weight: 600;
    font-size: 24px;
    color: #ffffff;
    line-height: 146%;
    letter-spacing: -2%;
    border: none;
    outline: none;
    position: relative;
    overflow: hidden;
    z-index: 1;
    box-shadow: 0px 4px 15px rgba(35, 198, 107, 0.2);
    transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
    &:hover {
      background: linear-gradient(to right, #41e27d, #2b8c5a);
      transform: translateY(-3px);
      box-shadow: 0px 8px 25px rgba(53, 198, 107, 0.4);
      letter-spacing: -1%;
    }
    &:active {
      transform: translateY(-1px);
      box-shadow: 0px 4px 10px rgba(35, 198, 107, 0.3);
      background: linear-gradient(to right, #2b8c5a, #1c5d3b);
    }
    &::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 50%;
      height: 100%;
      background: linear-gradient(
        to right,
        rgba(255, 255, 255, 0) 0%,
        rgba(255, 255, 255, 0.3) 50%,
        rgba(255, 255, 255, 0) 100%
      );
      transform: skewX(-25deg);
      transition: all 0.7s ease;
      z-index: -1;
    }
    &::hover::before {
      left: 150%;
    }
  }
}

@media (max-width: 428px) {
  .aboutUs {
    flex-direction: column;
    gap: 40px;
    padding: 40px 16px;
  }

  .about-left,
  .about-right {
    width: 100%;
  }

  .about-right {
    gap: 30px;
    background-position: center 100px;

    h4 {
      font-size: 36px;
    }

    p {
      width: 100%;
      font-size: 16px;
    }
  }

  .zz-left {
    width: 250px;
    height: 250px;
  }

  .play {
    width: 100%;
    height: 180px;
    background-size: cover;

    button {
      width: 220px;
      height: 60px;
      font-size: 18px;
    }
  }
}
</style>
