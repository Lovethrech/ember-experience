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
        <NuxtLink :to="props.link" class="link">
            {{ props.name }}
        </NuxtLink>
    </div>
</template>

<style scoped>
#nav-menu .link{
    margin: auto 0;
}
.link{
    color: var(--color-background);
    text-transform: capitalize;
}
</style>