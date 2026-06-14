<template>
    <div class="footer">
        <div class="xc">
            <div class="log">
                <b>StarBucks </b>
            </div>
            <div class="fot-1">
                <p>Main</p>
                <span>Buy</span>
                <span>More</span>
            </div>
            <div class="fot-1">
                <p>We make</p>
                <span>Process</span>
            </div>
            <div class="fot-1">
                <p>Products</p>
                <span>Buy</span>
                <span>Cappuccino</span>
                <span>Fast</span>
                <span>Fast</span>
            </div>
            <div class="fot-1">
                <p>Events</p>
                <span>Eat</span>
                <span>Drinks</span>
            </div>
            <div class="fot-1">
                <p>Contacts</p>
                <span>Number</span>
                <span>Instagram</span>
            </div>
            <div class="fot-1">
                <img src="../../assets/svg/tepa.svg" alt="">
            </div>
        </div>
        <div class="end">
            <p>+7-999-999-99-99</p>
            <img src="../../assets/svg/grm.svg" alt="">
        </div>
    </div>
</template>

<script>
export default {

}
</script>

<style lang="scss" scoped>
$green-dark: #237249;
$green-light: #35c66b;

.footer {
    width: 100%;
    padding: 40px 130px;
    display: flex;
    flex-direction: column;
    gap: 82px;
    height: 350px;
    background-color: #0B0C0D;
}

.xc {
    display: flex;
    gap: 82px;
}

.log {
    b {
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

.fot-1 {
    display: flex;
    flex-direction: column;
    gap: 8px;

    p {
        font-family: Montserrat;
        font-weight: 400;
        font-style: Regular;
        font-size: 20px;
        line-height: 100%;
        letter-spacing: -1%;
        color: #BBB3B3;

    }

    span {
        font-family: Montserrat;
        font-weight: 400;
        font-style: Regular;
        font-size: 20px;
        line-height: 100%;
        letter-spacing: -1%;
        color: #BBB3B36E;
        cursor: pointer;

    }
}

.end {
    display: flex;
    justify-content: space-between;
    padding: 0 20px;
   

    p {
      font-family: Montserrat;
        font-weight: 800;
        font-style: ExtraBold;
        font-size: 26px;
        background: linear-gradient(to top, $green-dark, $green-light);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
        color: transparent;
        line-height: 109.00000000000001%;
        letter-spacing: -3%;
        cursor: pointer

    }
}

@media (max-width: 428px) {
    .footer {
        padding: 30px 20px;
        gap: 30px;
        height: auto;
    }

    .xc {
        flex-wrap: wrap;
        gap: 30px;
    }

    .log b {
        font-size: 28px;
    }

    .fot-1 {
        p, span {
            font-size: 16px;
        }
    }

    .end {
        padding: 0;
        flex-direction: column;
        align-items: flex-start;
        gap: 16px;

        p {
            font-size: 20px;
        }
    }
}
</style>