<template>
  <header>
    <div class="container">
      <div>
        <p>Admin</p>
        <span>info@mail.ru</span>
      </div>
      <div>
        <div class="btn">Новый раздел</div>
        <div class="btn">Редактировать раздел</div>
      </div>
      <div>
        <div>
          <LogoutIcon />
        </div>
        <p>Выйти</p>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import LogoutIcon from '../icons/LogoutIcon.vue';
</script>

<style scoped></style>
