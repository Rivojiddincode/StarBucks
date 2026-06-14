<template>
    <div class="contact">
        <div class="left-contact">
            <h5>Our <br>
                <span class="hu">Contacts</span>
            </h5>
            <p>Have time to buy the most harmonious drinks in the new Starbucks coffee and don't forget about the
                discount!</p>
            <div class="contact-icons">
                <img src="../../assets/svg/grm.svg" alt="">
                <p>@supercoffee</p>

            </div>
            <div class="contact-icons">
                <img src="../../assets/svg/tel.svg" alt="">
                <p>+7-999-999-99-99</p>

            </div>
        </div>
        <div class="right-contact">
            <img src="../../assets/png/rs.png" alt="">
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

.contact {
    display: flex;
    padding: 60px 110px;
    gap: 200px;
    width: 100%;
    background-image: url(../../assets/svg/chiziq.svg);
    background-repeat: no-repeat;
    background-size: 100% 100%;

    .left-contact {
        display: flex;
        flex-direction: column;
        gap: 52px;
        align-items: start;
    }

    h5 {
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

    p {
        font-family: Montserrat;
        font-weight: 400;
        font-style: Regular;
        font-size: 20px;
        line-height: 163%;
        letter-spacing: -2%;
        color: #d9d9d9;
        width: 387px;

    }
}

.hu {
    background: linear-gradient(to top, $green-dark, $green-light);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    line-height: 109.00000000000001%;
    letter-spacing: -3%;
}

.contact-icons {
    display: flex;
    align-items: center;
    gap: 15px;

    img {
        width: 70px;
        height: 70px;
    }

    p {
        font-family: Montserrat;
        font-weight: 500;
        font-style: Medium;
        font-size: 32px;
        line-height: 132%;
        letter-spacing: 0%;
        color: #ffffff;

    }
}

@media (max-width: 428px) {
    .contact {
        flex-direction: column;
        padding: 30px 16px;
        gap: 30px;

        .left-contact {
            gap: 24px;
        }

        h5 {
            width: 100%;
            font-size: 36px;
        }

        p {
            width: 100%;
            font-size: 16px;
        }
    }

    .right-contact {
        width: 100%;

        img {
            width: 100%;
            height: auto;
        }
    }

    .contact-icons {
        gap: 10px;

        img {
            width: 40px;
            height: 40px;
        }

        p {
            font-size: 18px;
        }
    }
}
</style>