<script setup lang="ts">
import { ref } from "vue";

import TextInput from "../../components/inputs/TextInput.vue";
import PassInput from "../../components/inputs/PassInput.vue";
import ButtonDefault from "../../components/buttons/ButttonDefault.vue";

const email = ref("");
const password = ref("");

const handleLogin = () => {
  console.log("login");
};
</script>

<template>
  <div class="auth-page container">
    <div>
      <h1>ЛОГО</h1>
    </div>
    <div class="form-auth">
      <h2>Вход</h2>
      <TextInput placeholder="Email" v-model="email" />
      <PassInput placeholder="Password" v-model="password" />
      <ButtonDefault text="Войти" @click="handleLogin" />
    </div>
    <div>
      <RouterLink to="/">Забыли пароль?</RouterLink>
    </div>
  </div>
</template>

<style scoped lang="scss"></style>
