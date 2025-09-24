<script setup lang="ts">
    withDefaults(
        defineProps<{
        prefix: string,
        person: {
            firstname: string,
            lastname: string
        }
    }>(), {
        prefix: 'Bonjour',
        person: () => ({ firstname: 'Jane', lastname: 'Doe' })
    }
    )

    defineEmits<{
        demo: [firstname: string, lastname: string]
    }>()
</script>

<template>
    <p @click="$emit('demo', person.firstname, person.lastname)">
        {{ prefix }} {{ person.firstname }} {{ person.lastname }}
    </p>
</template>