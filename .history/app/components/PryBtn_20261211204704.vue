<script setup>
const props=defineProps({
    name:{
        type:String,
        required: true
    },
    link:{
        type:String,
        required: true
    }
})
</script>

<template>
    <div class="primary-button-ctn">
        <NuxtLink to="/" class="link">
            <p>{{ name }}</p>
        </NuxtLink>
    </div>
</template>

<style scoped>
.primary-button-ctn{
    display: flex;
    align-items: center;
}
.link p{
    padding: 10px 20px;
    background-color:var(--bg-color-primary-button);
    width: 100%;
    color:#ffffff;
    font-size:14px;
    font-weight:700;
    transition: transform;
}
.link p:hover{
    cursor: pointer;
    background-color: #ffffff;
    color: #000000;
    transform: scaleX(1.05);
    transition: all .2s ease-in-out;
    
}
</style>