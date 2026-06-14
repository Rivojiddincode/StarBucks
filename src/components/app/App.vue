<template>
    <div>
    <Header/>
    <Hero/>
    <Features/>
    <AboutUs/>
    <Products/>
    <Events/>
    <Contact/>
    <Footer/>
    </div>
</template>

<script>
import AboutUs from '../AboutUs/AboutUs.vue';
import Features from '../Features/Features.vue';
import Header from '../header/Header.vue';
import Hero from '../Hero/Hero.vue';
import Products from '../Products/Products.vue';
import Footer from '../Footer/Footer.vue';
import Events from '../Events/Events.vue';
import Contact from '../contact/Contact.vue';


    export default {
        components:{
            Header,
            Hero,
            Features,
            AboutUs,
            Products,
            Events,
            Contact,
            Footer,
        }
    }
</script>

<style lang="scss" scoped>

</style>