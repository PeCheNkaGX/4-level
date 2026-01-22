<template>
  <v-container>
    <v-row class="mt-5" justify="center">
      <v-col cols="12" md="8">
        <v-card class="pa-5" color="grey-lighten-5">
          <v-card-title class="headline text-center text-deep-purple">
            Добро пожаловать в вашу коллекцию фильмов!
          </v-card-title>
          <v-card-text class="text-body-1">
            <p>Здесь вы можете вести учёт просмотренных фильмов, оценивать их и добавлять заметки.</p>
            <p>Используйте навигацию вверху, чтобы перейти к <strong>Коллекции</strong> или <strong>Добавить новый фильм</strong>.</p>
          </v-card-text>
          <v-card-actions class="justify-center">
            <v-btn color="deep-purple" :to="{ name: 'collection' }" size="large">
              Посмотреть коллекцию
            </v-btn>
          </v-card-actions>
        </v-card>

        <v-row class="mt-10" justify="space-around">
          <v-col v-for="stat in stats" :key="stat.title" cols="12" sm="4">
            <v-card class="text-center pa-4">
              <v-icon size="60" :color="stat.color">{{ stat.icon }}</v-icon>
              <v-card-title class="text-h5">{{ stat.value }}</v-card-title>
              <v-card-subtitle>{{ stat.title }}</v-card-subtitle>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'

const stats = ref([
  { title: 'Всего фильмов', value: '12', icon: 'mdi-movie', color: 'blue' },
  { title: 'Средняя оценка', value: '7.8', icon: 'mdi-star', color: 'amber' },
  { title: 'Любимый жанр', value: 'Фантастика', icon: 'mdi-rocket', color: 'red' },
])
</script>