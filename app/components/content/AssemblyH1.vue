<template>
    <h1 :id="props.id" class="text-2xl font-bold mb-4">
        <slot />
    </h1>
</template>

<script setup lang="ts">
const props = defineProps<{
	id?: string
}>();
</script>
