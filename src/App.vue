<template>
  <div class="app">
    <div class="top-section">
      <div class="selected-left box">
        <div class="selected-items">
          <div v-for="item in selectedUserItems" :key="item.id" class="item user-selected">
            {{ item.name }}
          </div>
        </div>
        <p>selected: {{ selectedUserItems.length }} / 6</p>
      </div>

      <div class="selected-right box">
        <div v-if="selectedChoiceItem" class="item choice-selected big">
          {{ selectedChoiceItem.name }}
        </div>
        <div v-else>SELECTED ITEM</div>
      </div>
    </div>

    <div class="bottom-section">
      <div class="box" :class="{ limit: isLimitReached }">
        <h3>User Items</h3>
        <div class="items">
          <div
              v-for="item in userItems"
              :key="item.id"
              :class="['item', { selected: selectedUserItems.includes(item) }]"
              @click="toggleUserItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>

      <div class="box">
        <h3>Available Items</h3>
        <div class="items">
          <div
              v-for="item in choiceItems"
              :key="item.id"
              :class="['item', { selectedChoice: selectedChoiceItem?.id === item.id }]"
              @click="selectChoiceItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from "vue";

const userItems = ref([
  { id: 1, name: "Shoes 1" },
  { id: 2, name: "Shoes 2" },
  { id: 3, name: "Shoes 3" },
  { id: 4, name: "Shoes 4" },
  { id: 5, name: "T-shirt 1" },
  { id: 6, name: "T-shirt 2" },
  { id: 7, name: "T-shirt 3" },
  { id: 8, name: "T-shirt 4" },
]);

const choiceItems = ref([
  { id: 11, name: "Jacket 1" },
  { id: 12, name: "Jacket 2" },
  { id: 13, name: "Jacket 3" },
  { id: 14, name: "Jacket 4" },
  { id: 15, name: "Hoodie 1" },
  { id: 16, name: "Hoodie 2" },
  { id: 17, name: "Hoodie 3" },
  { id: 18, name: "Hoodie 4" },
]);

const selectedUserItems = ref([]);
const selectedChoiceItem = ref(null);
const isLimitReached = ref(false);

const toggleUserItem = (item) => {
  const index = selectedUserItems.value.findIndex((i) => i.id === item.id);
  if (index > -1) {
    selectedUserItems.value.splice(index, 1);
  } else if (selectedUserItems.value.length < 6) {
    selectedUserItems.value.push(item);
  } else {
    isLimitReached.value = true;
    setTimeout(() => (isLimitReached.value = false), 500);
    alert("Вы можете выбрать максимум 6 предметов!");
  }
};

const selectChoiceItem = (item) => {
  selectedChoiceItem.value =
      selectedChoiceItem.value?.id === item.id ? null : item;
};

watch(
    [selectedUserItems, selectedChoiceItem],
    ([user, choice]) => {
      localStorage.setItem("selectedUserItems", JSON.stringify(user));
      localStorage.setItem("selectedChoiceItem", JSON.stringify(choice));
    },
    { deep: true }
);

onMounted(() => {
  const savedUser = JSON.parse(localStorage.getItem("selectedUserItems") || "[]");
  const savedChoice = JSON.parse(localStorage.getItem("selectedChoiceItem") || "null");

  selectedUserItems.value = userItems.value.filter((u) =>
      savedUser.some((s) => s.id === u.id)
  );

  if (savedChoice) {
    const found = choiceItems.value.find((c) => c.id === savedChoice.id);
    if (found) selectedChoiceItem.value = found;
  }
});
</script>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 20px;
  font-family: sans-serif;
}

.top-section {
  display: flex;
  justify-content: space-between;
}

.bottom-section {
  display: flex;
  justify-content: space-between;
  gap: 20px;
}

.box {
  border: 2px solid black;
  padding: 10px;
  width: 48%;
  transition: 0.3s;
}

.box.limit {
  border-color: red;
  animation: blink 0.3s ease-in-out;
}

@keyframes blink {
  0% { background: rgba(255, 0, 0, 0.1); }
  50% { background: rgba(255, 0, 0, 0.3); }
  100% { background: rgba(255, 0, 0, 0.1); }
}

.items {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.item {
  border: 2px solid black;
  padding: 5px 10px;
  cursor: pointer;
  user-select: none;
  transition: 0.2s;
}

.item.selected {
  background: #a8f5a2;
  border-color: #3b873e;
}

.item.selectedChoice {
  background: #a2c4f5;
  border-color: #2b57a5;
}

.item.big {
  font-weight: bold;
  font-size: 18px;
  text-align: center;
}

.user-selected {
  background: #c8f7c5;
  color: black;
}

.choice-selected {
  background: #c5d9f7;
  color: black;
}

.selected-left {
  width: 48%;
}

.selected-right {
  width: 48%;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
