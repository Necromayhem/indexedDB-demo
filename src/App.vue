<script setup>
import { ref } from 'vue';

const db = ref(null)
const dbName = ref('MyDatabase')
const currentStoreName = ref('')
const newStoreName = ref('')
const noteText = ref('')
const storesList = ref([])

const initDB = () => {
  const request = indexedDB.open(dbName.value)

  request.onupgradeneeded = e => {
    db.value = e.target.result
    alert("База данных создана/обновлена!");
  }

  request.onsuccess = e => {
    db.value = e.target.result
    storesList.value = Array.from(db.value.objectStoreNames)
    alert("Подключение к базе данных успешно!");
  }

  request.onerror = e => {
    alert(`Ошибка! ${e.target.error}`)
  }
}

const createStore = () => {
  if (!db.value) {
    alert("Сначала подключитесь к базе данных!")
    return
  }
  
  if (!newStoreName.value.trim()) {
    alert("Введите название хранилища!")
    return
  }

  db.value.close()
  
  const request = indexedDB.open(dbName.value, db.value.version + 1)

  request.onupgradeneeded = e => {
    const database = e.target.result
    if (!database.objectStoreNames.contains(newStoreName.value)) {
      database.createObjectStore(newStoreName.value, { keyPath: "id", autoIncrement: true })
      alert(`Хранилище "${newStoreName.value}" создано!`)
    }
  }

  request.onsuccess = e => {
    db.value = e.target.result
    storesList.value = Array.from(db.value.objectStoreNames)
    newStoreName.value = ''
  }

  request.onerror = e => {
    alert(`Ошибка создания хранилища! ${e.target.error}`)
  }
}

const addNote = () => {
  if (!db.value) {
    alert("Сначала подключитесь к базе данных!")
    return
  }
  
  if (!currentStoreName.value) {
    alert("Выберите хранилище!")
    return
  }
  
  if (!noteText.value.trim()) {
    alert("Заметка не может быть пустой!")
    return
  }

  const note = {
    text: noteText.value,
    createdAt: new Date().toISOString()
  }

  const tx = db.value.transaction([currentStoreName.value], "readwrite")
  
  tx.onerror = e => alert(`Ошибка транзакции! ${e.target.error}`)
  
  const store = tx.objectStore(currentStoreName.value)
  const request = store.add(note)
  
  request.onsuccess = () => {
    alert("Заметка успешно добавлена!")
    noteText.value = '' 
  }
  
  request.onerror = e => alert(`Ошибка добавления! ${e.target.error}`)
}

const getNotes = async () => {
  if (!db.value || !currentStoreName.value) return []
  
  return new Promise((resolve, reject) => {
    const tx = db.value.transaction([currentStoreName.value], "readonly")
    const store = tx.objectStore(currentStoreName.value)
    const request = store.getAll()
    
    request.onsuccess = () => resolve(request.result)
    request.onerror = e => reject(e.target.error)
  })
}
</script>

<template>
  <div>
    <h2>Управление базой данных</h2>
    <input type="text" v-model="dbName" placeholder="Название базы данных">
    <button @click="initDB">Подключиться к БД</button>
  </div>

  <div v-if="db">
    <h3>Хранилища</h3>
    <input type="text" v-model="newStoreName" placeholder="Новое хранилище">
    <button @click="createStore">Создать хранилище</button>
    
    <div v-if="storesList.length">
      <h4>Существующие хранилища:</h4>
      <select v-model="currentStoreName">
        <option value="">Выберите хранилище</option>
        <option v-for="store in storesList" :key="store" :value="store">
          {{ store }}
        </option>
      </select>
    </div>
  </div>

  <div v-if="currentStoreName">
    <h3>Добавить заметку в "{{ currentStoreName }}"</h3>
    <textarea v-model="noteText" placeholder="Текст заметки"></textarea>
    <button @click="addNote">Добавить заметку</button>
  </div>
</template>

