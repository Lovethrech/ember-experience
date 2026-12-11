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
    background-color:var(--bg-color-primary-button);
    display: flex;
    align-items: center;
}
.primary-button-ctn:hover{
    
    
}
.link p{
    padding: 10px 20px;
    background-color:var(--bg-color-primary-button);
    width: 100%;
    color:#ffffff;
    font-size:14px;
    font-weight:700;
}
.link p:hover{
    background-color: #ffffff;
    color: #000000;
}
</style>