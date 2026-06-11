<template>
    <div>
        <NuxtLink to="/" class="item">home</NuxtLink>&nbsp;
        <NuxtLink to="/demo" class="item">demo</NuxtLink>&nbsp;
        <NuxtLink to="/vueuse" class="item">vueuse</NuxtLink>&nbsp;
        <NuxtLink to="/i18n" class="item">i18n</NuxtLink>&nbsp;
        <NuxtLink to="/shadcn" class="item">shadcn</NuxtLink>&nbsp;
        <!-- <h1>header</h1> -->
        <div class="main" style="height: 80vh;">
            <slot />
        </div>
        <!-- <div>footer</div> -->
    </div>
</template>

<script setup lang="ts">

</script>

<style scoped>

</style>