<template>
  <div id="app">
    <UserDashboard v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
    <UserLogin v-else @logout="isLoggedIn = false" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
  </div>
</template>

<script>

import UserLogin from '@/components/UserLogin.vue';
import UserDashboard from '@/components/UseDashboard.vue';

export default {
  name: 'App',
  components: {
    UserDashboard, UserLogin
    // SOAL: panggil components yang akan digunakan
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>