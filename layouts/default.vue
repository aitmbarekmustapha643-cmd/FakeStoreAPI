<template>
    <div>
        <header class="shadow-sm bg-white">
            <nav class="container mx-auto p-4 flex justify-between">
                <NuxtLink to="/" class="font-bold btn">Mon Store</NuxtLink>
                <ul class="flex gap-4">
                    <li><NuxtLink to="/">Accueil</NuxtLink></li>
                    <li><NuxtLink to="/about">About</NuxtLink></li>
                    <li><NuxtLink to="/products">Products</NuxtLink></li>
                </ul>
            </nav>
        </header>

        <div class="container mx-auto p-4">
            <slot />
        </div>

        <footer class="container mx-auto p-4 text-center text-sm text-gray-500">
            © 2025 Mon Store – TP Nuxt 3
        </footer>
    </div>
</template>

<style scoped>
  .router-link-exact-active {
    color: #12b488;
  }
</style>
