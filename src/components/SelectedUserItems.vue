<script setup>
defineProps({
  selectedItems: {
    type: Array,
    required: true
  },
  maxItems: {
    type: Number,
    required: true
  }
})
</script>

<template>
  <div class="selected-container">
    <div class="selected-items-grid">
      <div v-for="item in selectedItems" :key="item.id" class="item-box">
        {{ item.name }}
      </div>
    </div>
    <div class="counter">
        selected: {{ selectedItems.length }} / {{ maxItems }}
    </div>
  </div>
</template>

<style scoped>
.selected-container {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
}

.selected-items-grid {
  display: flex;
  flex-wrap: wrap;
  align-content: flex-start;
}

.item-box {
  border: 2px solid black;
  padding: 10px;
  margin: 5px;
  display: inline-block;
  cursor: default;
  background: white;
}

.counter {
  margin-top: auto;
  padding-top: 10px;
}
</style>
