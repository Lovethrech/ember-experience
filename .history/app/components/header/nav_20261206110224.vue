<script setup>
const navLists=[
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
        <list class="header-menu-list" v-for="navList in navLists" :key="navList.id">
            <HeaderNavMenu :name="navList.name" :link="navList.link"/>
        </list>
    </div>
</template>

<style scoped>
#header-nav-ctn{
    display: flex;
    flex-direction: row;
    gap: 20px;
}
</style>