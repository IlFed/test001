<script setup>
import { ref, computed } from 'vue'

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
    // If clicking the already selected item, do we deselect? 
    // "Mechanics: Bottom right can choose only 1 item". Usually implies clicking another replaces it.
    // I'll assume clicking same does nothing or just keeps it selected. 
    // Let's allow deselecting if clicked again for better UX, or just strict single select.
    // Strict single select based on "Select 1 item" usually means it stays selected.
    selectedChoiceItem.value = item
}

</script>

<template>
  <div class="container">
    <!-- Top Row -->
    <div class="top-row">
      <!-- Top Left: Selected User Items -->
      <div class="block top-left">
        <div class="selected-items-grid">
          <div v-for="item in selectedUserItems" :key="item.id" class="item-box">
            {{ item.name }}
          </div>
        </div>
        <div class="counter">
            selected: {{ selectedUserItems.length }} / {{ maxUserItems }}
        </div>
      </div>

      <!-- Top Right: Selected Choice Item -->
      <div class="block top-right">
        <div v-if="selectedChoiceItem" class="item-box large">
            {{ selectedChoiceItem.name }}
        </div>
        <div v-else class="placeholder">
            SELECTED ITEM
        </div>
      </div>
    </div>

    <!-- Bottom Row -->
    <div class="bottom-row">
      <!-- Bottom Left: User Items Selection -->
      <div class="block bottom-left">
        <div class="items-grid">
            <div 
                v-for="item in userItems" 
                :key="item.id" 
                class="item-box clickable"
                :class="{ selected: selectedUserItems.find(i => i.id === item.id) }"
                @click="toggleUserItem(item)"
            >
                {{ item.name }}
            </div>
        </div>
      </div>

      <!-- Bottom Right: Choice Items Selection -->
      <div class="block bottom-right">
        <div class="items-grid">
            <div 
                v-for="item in choiceItems" 
                :key="item.id" 
                class="item-box clickable"
                :class="{ selected: selectedChoiceItem?.id === item.id }"
                @click="selectChoiceItem(item)"
            >
                {{ item.name }}
            </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
    display: flex;
    flex-direction: column;
    gap: 20px;
    padding: 20px;
    max-width: 1200px; /* Optional constraint */
    margin: 0 auto;
    font-family: sans-serif;
}

.top-row, .bottom-row {
    display: flex;
    gap: 20px;
}

.block {
    border: 2px solid black;
    padding: 10px;
    min-height: 200px; 
}

/* Layout proportions based on image */
.top-left {
    flex: 0 0 30%; /* Roughly 1/3 */
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.top-right {
    flex: 0 0 30%; /* Roughly 1/3, but image shows it aligned to right? */
    /* Wait, image shows:
       Top Left Box --- space --- Top Right Box
       Bottom Left Box --- space --- Bottom Right Box
    */
    margin-left: auto; /* Push to right? Or just grid columns */
    display: flex;
    align-items: center;
    justify-content: center;
}

/* Let's actually match the image better. 
   The image shows 2 columns. 
   Left Column: Top Box (small), Bottom Box (tall).
   Right Column: Top Box (small), Bottom Box (tall).
   Wait, the image shows:
   Top Left: Small box
   Top Right: Small box
   Bottom Left: Tall box
   Bottom Right: Tall box
   
   Actually, looking at the image:
   Row 1: [ Box ] ....................... [ Box ]
   Row 2: [ Large Box ] . [ Large Box ]
   
   So it's effectively a 2-column grid.
*/
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto 1fr;
    gap: 20px 40px; /* Row gap, Col gap */
    height: 90vh;
}

.top-left {
    grid-column: 1;
    grid-row: 1;
    width: 50%; /* It looks smaller in width than the bottom block in the image? */
    /* Actually image schema:
       Top Left box is aligned with left edge of bottom left box.
       Top Right box is aligned with right edge of bottom right box? 
       No, looks like Top Right is just standalone.
       
       Let's stick to flex rows to be safe, or refined grid.
       The user said "Schematic page".
       I'll make the bottom blocks take full width of their columns.
       The top blocks can be sized accordingly.
    */
    width: 100%;
    max-width: 300px;
}

.top-right {
    grid-column: 2;
    grid-row: 1;
    justify-self: end; /* Align to right edge */
    width: 100%;
    max-width: 300px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
}

.bottom-left {
    grid-column: 1;
    grid-row: 2;
}

.bottom-right {
    grid-column: 2;
    grid-row: 2;
}

/* Item Styling */
.item-box {
    border: 2px solid black;
    padding: 10px;
    margin: 5px;
    display: inline-block;
    cursor: default;
    background: white;
}

.item-box.clickable {
    cursor: pointer;
}

.item-box.clickable:hover {
    background-color: #f0f0f0;
}

.item-box.selected {
    background-color: #ddd; /* Visual feedback for selection in bottom lists? Image doesn't show strictly, but good for UX */
}

/* Grids inside blocks */
.selected-items-grid {
    display: flex;
    flex-wrap: wrap;
    align-content: flex-start;
}

.items-grid {
    display: flex;
    flex-wrap: wrap;
    align-content: flex-start;
}

.large {
    font-size: 1.2em;
    font-weight: bold;
    border: none;
}

.counter {
    margin-top: auto;
    padding-top: 10px;
}
</style>
