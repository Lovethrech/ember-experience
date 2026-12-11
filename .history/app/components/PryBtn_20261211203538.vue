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
    padding: 10px;
    background-color:var(--bg-color-primary-button);
    color:#000000;
    display: flex;
    align-items: center;
}
.link p{
    margin: auto 0;
}
</style>