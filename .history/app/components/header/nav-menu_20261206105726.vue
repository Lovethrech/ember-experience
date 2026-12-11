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
        <RoutLink to="/" class="link">
            {{ name }}
        </RoutLink>
    </div>
</template>

<style scoped>
#nav-menu .link{
    margin: auto 0;
}
</style>