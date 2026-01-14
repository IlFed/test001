<script setup>
import { ref, computed } from 'vue'
import SelectedUserItems from './SelectedUserItems.vue'
import SelectedChoiceItem from './SelectedChoiceItem.vue'
import ItemsGrid from './ItemsGrid.vue'

const userItems = [
    { "id": 1, "name": "Shoes 1" },
    { "id": 2, "name": "Shoes 2" },
    { "id": 3, "name": "Shoes 3" },
    { "id": 4, "name": "Shoes 4" },
    { "id": 5, "name": "T-shirt 1" },
    { "id": 6, "name": "T-shirt 2" },
    { "id": 7, "name": "T-shirt 3" },
    { "id": 8, "name": "T-shirt 4" }
]

const choiceItems = [
    { "id": 11, "name": "Jacket 1" },
    { "id": 12, "name": "Jacket 2" },
    { "id": 13, "name": "Jacket 3" },
    { "id": 14, "name": "Jacket 4" },
    { "id": 15, "name": "Hoodie 1" },
    { "id": 16, "name": "Hoodie 2" },
    { "id": 17, "name": "Hoodie 3" },
    { "id": 18, "name": "Hoodie 4" }
]

const selectedUserItems = ref([])
const selectedChoiceItem = ref(null)

const maxUserItems = 6

const toggleUserItem = (item) => {
    const index = selectedUserItems.value.findIndex(i => i.id === item.id)
    if (index !== -1) {
        selectedUserItems.value.splice(index, 1)
    } else {
        if (selectedUserItems.value.length < maxUserItems) {
            selectedUserItems.value.push(item)
        }
    }
}

const selectChoiceItem = (item) => {
    selectedChoiceItem.value = item
}

const selectedUserItemIds = computed(() => selectedUserItems.value.map(i => i.id))
const selectedChoiceItemId = computed(() => selectedChoiceItem.value ? [selectedChoiceItem.value.id] : [])

</script>

<template>
  <div class="container">
      <!-- Top Left: Selected User Items -->
      <div class="block top-left">
        <SelectedUserItems 
            :selectedItems="selectedUserItems" 
            :maxItems="maxUserItems" 
        />
      </div>

      <!-- Top Right: Selected Choice Item -->
      <div class="block top-right">
        <SelectedChoiceItem 
            :selectedItem="selectedChoiceItem" 
        />
      </div>

      <!-- Bottom Left: User Items Selection -->
      <div class="block bottom-left">
        <ItemsGrid 
            :items="userItems" 
            :selectedIds="selectedUserItemIds"
            @select="toggleUserItem"
        />
      </div>

      <!-- Bottom Right: Choice Items Selection -->
      <div class="block bottom-right">
        <ItemsGrid 
            :items="choiceItems" 
            :selectedIds="selectedChoiceItemId"
            @select="selectChoiceItem"
        />
      </div>
  </div>
</template>

<style scoped>
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto 1fr;
    gap: 20px 40px; /* Row gap, Col gap */
    height: 90vh;
    padding: 20px;
    max-width: 1200px;
    margin: 0 auto;
    font-family: sans-serif;
}

.block {
    border: 2px solid black;
    padding: 10px;
    min-height: 200px; 
    box-sizing: border-box;
}

.top-left {
    grid-column: 1;
    grid-row: 1;
}

.top-right {
    grid-column: 2;
    grid-row: 1;
}

.bottom-left {
    grid-column: 1;
    grid-row: 2;
}

.bottom-right {
    grid-column: 2;
    grid-row: 2;
}

</style>
