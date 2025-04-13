<script setup>
import { ref } from 'vue';
import Dialog from 'primevue/dialog';
import ChampionIcon from './icons/ChampionIcon.vue';

const visible = ref(false);
const props = defineProps({
    modelValue: {
        type: String,
        default: 'Khazix'
    }
});

const show = () => {
    visible.value = true;
};

defineExpose({ show });

const emit = defineEmits(['select', 'update:modelValue']);

const selectChampion = (champion) => {
    emit('update:modelValue', champion);
    visible.value = false;
};
</script>

<template>
    <Dialog v-model:visible="visible" modal header="Select Champion" :style="{ width: '50vw' }">
        <div class="champion-grid">
            <div class="champion-item" @click="selectChampion('Khazix')">
                <ChampionIcon champion="Khazix" size="64" />
                <span class="champion-name">Kha'Zix</span>
            </div>
            <div class="champion-item" @click="selectChampion('Jinx')">
                <ChampionIcon champion="Jinx" size="64" />
                <span class="champion-name">Jinx</span>
            </div>
        </div>
    </Dialog>
</template>

<style scoped>
.champion-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
    gap: 1rem;
    padding: 1rem;
}

.champion-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    cursor: pointer;
    padding: 0.5rem;
    border-radius: 8px;
    transition: background-color 0.2s;
}

.champion-item:hover {
    background-color: var(--surface-hover);
}

.champion-name {
    font-size: 0.875rem;
    color: var(--text-color);
    text-align: center;
}
</style>
