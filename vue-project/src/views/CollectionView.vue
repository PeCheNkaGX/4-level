<template>
  <v-container>
    <h1 class="text-h3 mb-5 text-center">Моя коллекция</h1>

    <v-text-field
      v-model="search"
      label="Поиск фильма..."
      prepend-inner-icon="mdi-magnify"
      variant="outlined"
      class="mb-5"
    ></v-text-field>

    <v-row>
      <v-col
        v-for="movie in filteredMovies"
        :key="movie.id"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-card class="h-100" hover>
          <v-img :src="movie.poster" height="300px" cover></v-img>
          <v-card-title>{{ movie.title }} ({{ movie.year }})</v-card-title>
          <v-card-subtitle>
            <v-chip v-for="genre in movie.genres" :key="genre" size="small" class="mr-1 mb-1">
              {{ genre }}
            </v-chip>
          </v-card-subtitle>
          <v-card-text>
            <v-rating
              :model-value="movie.rating"
              half-increments
              readonly
              color="amber"
              size="small"
            ></v-rating>
            <p class="text-caption mt-2">{{ movie.description.substring(0, 100) }}...</p>
          </v-card-text>
          <v-card-actions>
            <v-btn color="deep-purple" variant="text" @click="openDialog(movie)">
              Подробнее
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>

    <!-- Диалог с подробной информацией -->
    <v-dialog v-model="dialog" max-width="500">
      <v-card v-if="selectedMovie">
        <v-img :src="selectedMovie.poster" height="250px" cover></v-img>
        <v-card-title>{{ selectedMovie.title }}</v-card-title>
        <v-card-subtitle>
          Год: {{ selectedMovie.year }} | Рейтинг: {{ selectedMovie.rating }}/10
        </v-card-subtitle>
        <v-card-text>
          <p><strong>Жанры:</strong>
            <v-chip v-for="genre in selectedMovie.genres" :key="genre" size="small" class="mr-1">
              {{ genre }}
            </v-chip>
          </p>
          <p><strong>Описание:</strong> {{ selectedMovie.description }}</p>
          <p><strong>Дата добавления:</strong> {{ selectedMovie.addedDate }}</p>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="grey" variant="text" @click="dialog = false">
            Закрыть
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, computed } from 'vue'

const search = ref('')

const movies = ref([
  {
    id: 1,
    title: 'Начало',
    year: 2010,
    genres: ['Фантастика', 'Триллер', 'Драма'],
    rating: 8.8,
    description: 'Сон внутри сна, кражя идей и путешествия по подсознанию.',
    poster: 'https://m.media-amazon.com/images/M/MV5BMjAxMzY3NjcxNF5BMl5BanBnXkFtZTcwNTI5OTM0Mw@@._V1_.jpg',
    addedDate: '2023-10-15'
  },
  {
    id: 2,
    title: 'Побег из Шоушенка',
    year: 1994,
    genres: ['Драма'],
    rating: 9.3,
    description: 'Невиновный банкир приспосабливается к жизни в тюрьме.',
    poster: 'https://m.media-amazon.com/images/M/MV5BNDE3ODcxYzMtY2YzZC00NmNlLWJiNDMtZDViZWM2MzIxZDYwXkEyXkFqcGdeQXVyNjAwNDUxODI@._V1_.jpg',
    addedDate: '2023-09-22'
  },
  {
    id: 3,
    title: 'Интерстеллар',
    year: 2014,
    genres: ['Фантастика', 'Драма', 'Приключения'],
    rating: 8.6,
    description: 'Исследование космоса в поисках нового дома для человечества.',
    poster: 'https://m.media-amazon.com/images/M/MV5BZjdkOTU3MDktN2IxOS00OGEyLWFmMjktY2FiMmZkNWIyODZiXkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_.jpg',
    addedDate: '2024-01-10'
  },
  {
    id: 4,
    title: 'Король Лев',
    year: 1994,
    genres: ['Мультфильм', 'Драма', 'Приключения'],
    rating: 8.5,
    description: 'Молодой лев Симба борется за своё место в «Круге жизни».',
    poster: 'https://m.media-amazon.com/images/M/MV5BYTYxNGMyZTYtMjE3MS00MzNjLWFjNmYtMDk3N2FmM2JiM2M1XkEyXkFqcGdeQXVyNjY5NDU4NzI@._V1_.jpg',
    addedDate: '2023-12-05'
  }
])

const filteredMovies = computed(() => {
  if (!search.value) return movies.value
  const query = search.value.toLowerCase()
  return movies.value.filter(movie =>
    movie.title.toLowerCase().includes(query) ||
    movie.genres.some(genre => genre.toLowerCase().includes(query))
  )
})

const dialog = ref(false)
const selectedMovie = ref(null)

const openDialog = (movie) => {
  selectedMovie.value = movie
  dialog.value = true
}
</script>