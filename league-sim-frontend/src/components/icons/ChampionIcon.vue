<template>
    <img :src="imageUrl" :width="size" :height="size" :alt="champion" class="champion-icon" />
</template>

<script setup>
import { ref, watch, computed, onMounted } from 'vue';
const imageUrl = computed(() => {
    return `http://ddragon.leagueoflegends.com/cdn/14.24.1/img/champion/${props.champion}.png`;
});

const props = defineProps({
    champion: {
        type: String,
        required: true
    },
    size: {
        type: String,
        default: '64'
    }
});
</script>

<style scoped>
.champion-icon {
    border-radius: 50%;
    object-fit: cover;
}
</style>
