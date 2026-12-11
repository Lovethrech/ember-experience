<script setup>
const PryBtnName=ref("Contact Us");
const PryBtnLink=ref("/");
</script>

<template>
    <header id="main-header">
        <Logo/>
        <HeaderNav/>
        <PryBtn :name="PryBtnName" :link="PryBtnLink"/>
    </header>
</template>

<style scoped>
#main-header{
    position:absolute;
    top:0;
    left:0;
    width:100%;
    padding: 1vh 8vw;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    background-color:#000000b4;
}
</style>