<script setup>
const navList=[
    {
        "id": 1,
        "name":"home",
        "link":"/"
    },
    {
        "id": 2,
        "name":"about us",
        "link":"/"
    },
    {
        "id": 3,
        "name":"contact",
        "link":"/"
    },
    {
        "id": 4,
        "name":"blog",
        "link":"/"
    }
]
</script>

<template>
    <div id="header-nav-ctn">
        <list id="header-menu-list">
            <HeaderNavMenu/>
        </list>
    </div>
</template>

<style scoped>
#header-nav-ctn{
    margin: auto 0;
}
</style>