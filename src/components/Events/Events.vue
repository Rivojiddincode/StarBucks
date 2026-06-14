<template>
  <div class="events">
    <div class="event-name">
      <p>
        Only in 2021 we have made more than 100,000 orders for you, your loved ones, all of you, and
        in 2022 we are ready to destroy the market
      </p>
      <div class="ev-nm">
        <h3>
          Our New
          <span class="iurs"> Events </span>
        </h3>
      </div>
    </div>
    <div class="events-content">
      <div class="content-1">
        <div class="cont">
          <p>TWO COFFEE FOR 1 PRICE</p>
          <button>More</button>
        </div>
        <div class="cont2">
          <p>KITCHEN TOUR</p>
          <button>More</button>
        </div>
      </div>
      <div class="content-2">
        <div class="cont3">
          <p>FREE COFFEE FOR 3 COFFEE</p>
          <button>More</button>
        </div>
        <div class="cont4">
          <p>OUR INSTAGRAM</p>
          <button>More</button>
        </div>
        <div class="cont5">
          <p>WHERE ARE YOU CHOOSE US?</p>
          <button>More</button>
        </div>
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


@mixin card-base($bg-image, $width, $p-width) {
  width: $width;
  height: 260px;
  border-radius: 30px;
  background-image: url($bg-image);
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-position: center;
  padding: 44px 28px;
  display: flex;
  flex-direction: column;
  align-items: start;
  gap: 44px;
  transition: all 0.4s ease-in-out; 
  position: relative;
  overflow: hidden;

  &:hover {
    transform: translateY(-5px); 
    box-shadow: 0px 10px 30px rgba(53, 198, 107, 0.4); 
  }

  p {
    font-family: Montserrat;
    font-weight: 500;
    font-style: Medium;
    font-size: 32px;
    color: #ffffff;
    width: $p-width;
    line-height: 109%;
    letter-spacing: 0%;
  }

  button {
    width: 168px;
    height: 74px;
    border-radius: 83px;
    background: linear-gradient(to right, #35C66B, #237249);
    cursor: pointer;
    font-family: Montserrat;
    font-weight: 600;
    font-style: SemiBold;
    font-size: 24px;
    line-height: 146%;
    letter-spacing: -3%;
    color: #D9D9D9;
    border: none;
    transition: all 0.3s ease; 

   
    &:hover {
      background: linear-gradient(to right, #237249, #35C66B); 
      box-shadow: 0px 0px 20px rgba(53, 198, 107, 0.8); 
      color: #ffffff; 
      transform: scale(1.05); 
    }
  }
}

.events {
  display: flex;
  flex-direction: column;
  gap: 54px;
  padding: 45px 110px;
  background-image: url(../../assets/svg/chiziq.svg);
  background-repeat: no-repeat;
  background-size: 100% 100%;
}

.event-name {
  display: flex;
  margin-left: auto;
  gap: 92px;
  align-items: center;

  p {
    font-family: Montserrat;
    font-weight: 400;
    font-style: Regular;
    font-size: 20px;
    line-height: 163%;
    letter-spacing: -2%;
    color: #D9D9D9;
    width: 457px;
  }
}

.ev-nm {
  h3 {
    font-family: Montserrat;
    font-weight: 800;
    font-style: ExtraBold;
    font-size: 80px;
    color: #ffffff;
    width: 550px;
    line-height: 109%;
    letter-spacing: -3%;
    filter: drop-shadow(0px 0px 30px rgba(53, 198, 107, 0.6));
  }
}

.iurs {
  background: linear-gradient(to top, $green-dark, $green-light);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
  line-height: 109%;
  letter-spacing: -3%;
}

.events-content {
  display: flex;
  flex-direction: column;
  gap: 30px;

  .content-1 {
    display: flex;
    gap: 30px;

    
    .cont { @include card-base('../../assets/png/two.png', 614px, 270px); }
    .cont2 { @include card-base('../../assets/png/cof.png', 614px, 170px); }
  }
}

.content-2 {
  display: flex;
  gap: 30px;


  .cont3 { @include card-base('../../assets/png/bn.png', 401px, 240px); }
  .cont4 { @include card-base('../../assets/png/zn.png', 401px, 170px); }
  .cont5 { @include card-base('../../assets/png/ln.png', 401px, 294px); } 
}

@media (max-width: 428px) {
  .events {
    padding: 30px 16px;
    gap: 30px;
  }

  .event-name {
    flex-direction: column;
    align-items: flex-start;
    gap: 20px;
    margin-left: 0;

    p {
      width: 100%;
      font-size: 16px;
    }
  }

  .ev-nm {
    h3 {
      width: 100%;
      font-size: 36px;
    }
  }

  .events-content {
    gap: 16px;

    .content-1 {
      flex-direction: column;
      gap: 16px;
    }
  }

  .content-2 {
    flex-direction: column;
    gap: 16px;
  }

  .cont, .cont2, .cont3, .cont4, .cont5 {
    width: 100% !important;
    height: auto !important;
    min-height: 200px;
    padding: 24px 18px !important;
    gap: 24px !important;

    p {
      width: 100% !important;
      font-size: 20px !important;
    }

    button {
      width: 120px !important;
      height: 50px !important;
      font-size: 16px !important;
    }
  }
}
</style>

