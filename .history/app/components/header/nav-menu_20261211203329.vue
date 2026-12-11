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
    <list id="nav-menu">
        <NuxtLink :to="props.link" class="link">
            {{ props.name }}
        </NuxtLink>
    </list>
</template>

<style scoped>
#nav-menu{
    background-color: orange;
    margin: auto 0;
    
}
#nav-menu .link{
    margin: auto 0;
}
.link{
    color: var(--color-text);
    text-transform: capitalize;
    font-size:14px;
}
</style>