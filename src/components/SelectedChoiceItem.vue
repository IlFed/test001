<script setup>
defineProps({
  selectedItem: {
    type: Object,
    default: null
  }
})
</script>

<template>
  <div class="selected-choice-container">
    <div v-if="selectedItem" class="item-box large">
        {{ selectedItem.name }}
    </div>
    <div v-else class="placeholder">
        SELECTED ITEM
    </div>
  </div>
</template>

<style scoped>
.selected-choice-container {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
}

.item-box {
    padding: 10px;
    display: inline-block;
}

.large {
    font-size: 1.2em;
    font-weight: bold;
    border: none;
}

.placeholder {
    color: #888;
}
</style>
