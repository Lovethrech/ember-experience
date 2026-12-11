<script setup>
useHead({
    title: "Ember Experience | Home"
})
</script>

<template>
    <main id="home">
        <main id="home-hero">
            <Header/>
            <Hero/>
        </main>
    </main>
</template>

<style scoped>
#home-hero{
    min-height:90vh;
    width:100%;
    padding: 2vh 8vw;
    background: url(../assets/img/ember-hero.jpg) center no-repeat;
    background-size: 100% 100%;
}
</style>