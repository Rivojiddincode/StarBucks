<template>
  <div class="">
    <header>
      <div class="logo">
        <p>StarBucks</p>
      </div>
      <div class="nav">
        <router-link class="navigators" to="/">Home</router-link>
        <router-link class="navigators" to="/select">Select</router-link>
        <router-link class="navigators" to="/shop">Shop</router-link>
      </div>
    </header>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss">
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&family=Montserrat:ital,wght@0,100..900;1,100..900&family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap');
$green-dark: #237249;
$green-light: #35c66b;
header {
  width: 100%;
  display: flex;
  align-items: center;
  padding: 20px 130px;
  gap: 94px;

  .nav {
    display: flex;
    gap: 93px;

    .navigators {
      font-family: Montserrat, sans-serif; // sans-serif zaxira shrift uchun
      font-weight: 400;
      font-size: 19.17px;
      color: #d9d9d9;
      line-height: 100%;
      letter-spacing: 0%;
      vertical-align: bottom;
      cursor: pointer;
      text-shadow: 0px 4px 4px rgba(0, 0, 0, 0.25);
      text-decoration: none; 
      padding-bottom: 4px; 
      transition: all 0.3s ease; 

      &:hover {
        color: $green-light;
        text-shadow: 0px 4px 4px rgba(0, 0, 0, 0.15);
        transform: translateY(-2px);
      }

      &.router-link-exact-active,
      &.router-link-active {
        font-weight: 700;
        background: linear-gradient(to top, $green-dark, $green-light);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
        color: transparent;
        border-bottom: 2px solid $green-light;
      }
    }
  }
  .logo {

    p {
      font-family: Montserrat;
      font-weight: 800;
      font-style: ExtraBold;
      font-size: 37.6px;
      background: linear-gradient(to top, $green-dark, $green-light);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      color: transparent;
      line-height: 109.00000000000001%;
      letter-spacing: -3%;
      cursor: pointer;
    }
  }
}

@media (max-width: 428px) {
  header {
    padding: 16px 20px;
    gap: 20px;
    flex-direction: column;
    align-items: flex-start;

    .nav {
      gap: 24px;
      flex-wrap: wrap;

      .navigators {
        font-size: 16px;
      }
    }

    .logo {
      p {
        font-size: 28px;
      }
    }
  }
}
</style>
