<script setup>
useHead({
    title: "Ember Experience | Home"
})
</script>

<template>
    <main id="home">
        <main id="home-hero">
            <Header/>
        </main>
    </main>
</template>

<style scoped>
#home{
    padding:2vh 8vw;
}
#home-hero{
    background: url(../assets/img/ember-hero.jpg);
}
</style>