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
    min-height:90vh;
    background: url(../assets/img/ember-hero.jpg) top / 100vw no-repeat;
    background-size: contain;
    
}
</style>