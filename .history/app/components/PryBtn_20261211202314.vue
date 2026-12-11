<script setup>
const props=defineProps({
    name:{
        type:String,
        required: true
    },
    link:{
        type:String,
        required
    }
})
</script>

<template>
    <div class="primary-button-ctn">
        <NuxtLink to="/">

        </NuxtLink>
    </div>
</template>