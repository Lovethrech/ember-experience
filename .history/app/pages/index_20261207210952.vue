<script setup>
useHead({
    title: "Ember Experience | Home"
})
</script>

<template>
    <main id="home">
        <main id="home-hero">
            <Header/>
            <!-- padding:2vh 8vw; -->
        </main>
    </main>
</template>

<style scoped>
#home{
    
}
#home-hero{
    min-height:90vh;
    width:100%;
    padding: 2vh 8vw;
    background: url(../assets/img/ember-hero.jpg) center / 100vw no-repeat;
    background-size: cover;
    
}
</style>