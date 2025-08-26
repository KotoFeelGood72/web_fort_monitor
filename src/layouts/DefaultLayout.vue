<template>
  <div class="default">
    <HeaderApp />
    <RouterView />
    <!-- <div
      class="bg fixed top-0 left-0 w-full h-full bg-dark opacity-30 z-10"
      v-if="activeModal"
    ></div> -->
    <FooterApp />
  </div>
</template>

<script setup lang="ts">
// import { useRoute } from "vue-router";
import HeaderApp from "@/components/shared/HeaderApp.vue";
import FooterApp from "@/components/shared/FooterApp.vue";

// const { modals } = useModalStoreRefs();
// const route = useRoute();


// const activeModal = computed(() => {
//   return Object.entries(modals.value).find(([_, isActive]) => isActive)?.[0] || null;
// });
</script>

<style scoped lang="scss"></style>
