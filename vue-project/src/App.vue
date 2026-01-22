<template>
  <v-app>
    <v-app-bar color="deep-purple" dark>
      <v-app-bar-title>🍿 Моя коллекция фильмов</v-app-bar-title>
      <v-spacer></v-spacer>
      <v-btn :to="{ name: 'home' }" variant="text">Главная</v-btn>
      <v-btn :to="{ name: 'collection' }" variant="text">Коллекция</v-btn>
      <v-btn :to="{ name: 'add' }" variant="text">Добавить фильм</v-btn>
    </v-app-bar>

    <v-main>
      <router-view />
    </v-main>

    <v-footer app color="grey-darken-4" class="text-center d-flex flex-column">
      <div>© {{ new Date().getFullYear() }} — Моя коллекция фильмов</div>
      <div>Создано с помощью Vue.js и Vuetify</div>
    </v-footer>
  </v-app>
</template>

<script setup>
//
</script>