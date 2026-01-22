<template>
  <v-container>
    <v-row justify="center">
      <v-col cols="12" md="8" lg="6">
        <v-card class="pa-5">
          <v-card-title class="headline">Добавить новый фильм</v-card-title>

          <v-form @submit.prevent="addMovie" ref="form">
            <v-text-field
              v-model="newMovie.title"
              label="Название фильма"
              :rules="[v => !!v || 'Обязательное поле']"
              required
              class="mb-3"
            ></v-text-field>

            <v-text-field
              v-model="newMovie.year"
              label="Год выпуска"
              type="number"
              :rules="[v => !!v || 'Обязательное поле']"
              required
              class="mb-3"
            ></v-text-field>

            <v-combobox
              v-model="newMovie.genres"
              label="Жанры (вводите и нажимайте Enter)"
              multiple
              chips
              :rules="[v => v.length > 0 || 'Выберите хотя бы один жанр']"
            ></v-combobox>

            <v-textarea
              v-model="newMovie.description"
              label="Описание"
              rows="3"
              class="mb-3"
            ></v-textarea>

            <v-text-field
              v-model="newMovie.poster"
              label="Ссылка на постер (URL)"
              class="mb-3"
            ></v-text-field>

            <v-slider
              v-model="newMovie.rating"
              label="Ваша оценка"
              min="0"
              max="10"
              step="0.5"
              thumb-label
              class="mb-5"
            >
              <template v-slot:append>
                <v-text-field
                  v-model="newMovie.rating"
                  type="number"
                  style="width: 70px"
                  density="compact"
                  hide-details
                ></v-text-field>
              </template>
            </v-slider>

            <v-alert
              v-if="successMessage"
              type="success"
              class="mb-4"
            >
              {{ successMessage }}
            </v-alert>

            <v-btn type="submit" color="deep-purple" size="large" block>
              Добавить фильм
            </v-btn>
          </v-form>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const form = ref(null)
const successMessage = ref('')

const newMovie = ref({
  title: '',
  year: new Date().getFullYear(),
  genres: [],
  description: '',
  poster: '',
  rating: 5,
  addedDate: new Date().toISOString().split('T')[0]
})

const addMovie = async () => {
  const { valid } = await form.value.validate()
  
  if (valid) {
    // В реальном приложении здесь был бы запрос к серверу
    console.log('Фильм добавлен:', newMovie.value)
    
    successMessage.value = `Фильм "${newMovie.value.title}" успешно добавлен в коллекцию!`
    
    // Очищаем форму
    newMovie.value = {
      title: '',
      year: new Date().getFullYear(),
      genres: [],
      description: '',
      poster: '',
      rating: 5,
      addedDate: new Date().toISOString().split('T')[0]
    }
    
    form.value.reset()
    
    // Через 2 секунды перенаправляем в коллекцию
    setTimeout(() => {
      router.push({ name: 'collection' })
    }, 2000)
  }
}
</script>