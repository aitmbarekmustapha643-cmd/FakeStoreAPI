<template>
    <div>
        <header class="shadow-sm bg-white">
            <nav class="container mx-auto p-4 flex justify-between items-center">
                <button class="btn" @click="router.back()">← Back</button>
                <NuxtLink to="/products" class="font-bold">Products</NuxtLink>
            </nav>
        </header>

        <div class="container mx-auto p-4">
            <slot />
        </div>
    </div>
</template>

<script setup>
    const router = useRouter()
</script>
