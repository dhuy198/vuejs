<script setup>
import { ref, computed, onMounted } from "vue";
import ListItem from "./ListItem.vue";
const sorted = ref(true);
const storageItems = ref([]);

const init = () => {
  storageItems.value = getFromStorage();
  if (storageItems.value?.length === 0) {
    const Item = [
      { title: "Todo list 1", checked: false },
      { title: "Todo list 2", checked: true },
      { title: "Todo list 3", checked: false },
      { title: "Todo list 4", checked: false },
    ];
    setToStorage(Item);
    storageItems.value = Item;
  }
};
const sortedList = computed(() => {
  return sorted.value
    ? [...storageItems.value].sort(
        (a, b) => (a.checked ? 1 : 0) - (b.checked ? 1 : 0)
      )
    : storageItems.value;
});
const updateItem = (item) => {
  const it = findItem(item);
  toggleItemChecked(it);
  setToStorage(storageItems.value);
};

const findItem = (item) => {
  return storageItems.value.find((i) => i.title === item.title);
};

const toggleItemChecked = (item) => {
  item.checked = !item.checked;
};

const setToStorage = (items) => {
  localStorage.setItem("list_todo", JSON.stringify(items));
};
const getFromStorage = () => {
  const stored = localStorage.getItem("list_todo");
  if (stored) {
    return JSON.parse(stored);
  }
  return [];
};

onMounted(() => {
  init();
});
</script>

<template>
  <ul>
    <li key="index" v-for="(item, index) in sortedList">
      <ListItem @click="updateItem(item)" :is-checked="item.checked">{{
        item.title
      }}</ListItem>
    </li>
  </ul>

  <div>
    <button @click="sorted = !sorted">
      {{ sorted ? "No Sort" : "Sort" }}
    </button>
  </div>
</template>

<style scoped>
ul {
  list-style: none;
}
</style>
