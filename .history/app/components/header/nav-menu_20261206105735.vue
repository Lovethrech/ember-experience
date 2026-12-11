<script setup>
const props=defineProps({
    name: {
        type: String,
        required: true
    },
    link: {
        type: String,
        required: true
    }
})

</script>

<template>
    <div id="nav-menu">
        <tNuxtLink to="/" class="link">
            {{ name }}
        </tNuxtLink>
    </div>
</template>

<style scoped>
#nav-menu .link{
    margin: auto 0;
}
</style>