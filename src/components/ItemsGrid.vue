<script setup>
defineProps({
  items: {
    type: Array,
    required: true
  },
  selectedIds: {
    type: Array,
    default: () => []
  }
})

defineEmits(['select'])
</script>

<template>
  <div class="items-grid">
    <div 
      v-for="item in items" 
      :key="item.id" 
      class="item-box clickable"
      :class="{ selected: selectedIds.includes(item.id) }"
      @click="$emit('select', item)"
    >
      {{ item.name }}
    </div>
  </div>
</template>

<style scoped>
.items-grid {
  display: flex;
  flex-wrap: wrap;
  align-content: flex-start;
}

.item-box {
  border: 2px solid black;
  padding: 10px;
  margin: 5px;
  display: inline-block;
  cursor: pointer;
  background: white;
  transition: background-color 0.2s;
}

.item-box:hover {
  background-color: #f0f0f0;
}

.item-box.selected {
  background-color: #ddd;
}
</style>
