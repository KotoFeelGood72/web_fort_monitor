<script setup lang="ts">
import LoaderIcon from "../icons/LoaderIcon.vue";

interface Props {
  disabled?: boolean;
  text: string;
  loading?: boolean;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: "click"): void;
}>();

const handleClick = () => {
  if (!props.disabled) {
    emit("click");
  }
};
</script>

<template>
  <button
    class="button-default"
    type="button"
    :disabled="props.disabled"
    @click="handleClick"
  >
    <transition name="fade">
      <div class="loader-icon" v-if="loading">
        <LoaderIcon />
      </div>
    </transition>
    <p>{{ props.text }}</p>
  </button>
</template>

<style scoped lang="scss">
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
