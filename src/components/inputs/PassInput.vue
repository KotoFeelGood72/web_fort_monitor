<script setup lang="ts">
import { computed, ref } from 'vue';
import EyeIcon from '../icons/EyeIcon.vue';

interface Props {
  placeholder: string;
  modelValue: string;
  error?: boolean;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void;
}>();

const localValue = computed({
  get: () => props.modelValue,
  set: (value: string) => emit('update:modelValue', value)
});

const showPassword = ref(false);

const togglePasswordVisibility = () => {
  showPassword.value = !showPassword.value;
};
</script>

<template>
  <div class="input-container" :class="{ 'input-container--error': error }">
    <input
      :type="showPassword ? 'text' : 'password'"
      :placeholder="placeholder"
      v-model="localValue"
    />
    <button
      type="button"
      class="password-toggle"
      @click="togglePasswordVisibility"
      :aria-label="showPassword ? 'Скрыть пароль' : 'Показать пароль'"
    >
      <EyeIcon v-if="!showPassword" />
      <div class="eye-icon-container">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="22"
          height="16"
          viewBox="0 0 22 16"
          fill="none"
        >
          <path
            d="M11 0C3 0 0 8 0 8C0 8 3 16 11 16C19 16 22 8 22 8C22 8 19 0 11 0ZM11 2C16.276 2 18.9446 6.26709 19.8086 7.99609C18.9436 9.71309 16.255 14 11 14C5.724 14 3.05541 9.73291 2.19141 8.00391C3.05741 6.28691 5.745 2 11 2ZM11 4C8.791 4 7 5.791 7 8C7 10.209 8.791 12 11 12C13.209 12 15 10.209 15 8C15 5.791 13.209 4 11 4ZM11 6C12.105 6 13 6.895 13 8C13 9.105 12.105 10 11 10C9.895 10 9 9.105 9 8C9 6.895 9.895 6 11 6Z"
            fill="#808080"
            fill-opacity="0.52941"
          />
        </svg>
        <div class="slash-line"></div>
      </div>
    </button>
  </div>
</template>

<style scoped lang="scss">
.input-container {
  position: relative;
  display: flex;
  align-items: center;

  input {
    width: 100%;
    padding: 12px 40px 12px 12px;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    font-size: 16px;
    outline: none;
    transition: border-color 0.2s;

    &:focus {
      border-color: #3b82f6;
    }
  }

  .password-toggle {
    position: absolute;
    right: 12px;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    cursor: pointer;
    padding: 4px;
    border-radius: 4px;
    transition: background-color 0.2s;

    &:hover {
      background-color: rgba(0, 0, 0, 0.05);
    }

    &:focus {
      outline: 2px solid #3b82f6;
      outline-offset: 2px;
    }
  }

  .eye-icon-container {
    position: relative;
    display: inline-block;
  }

  .slash-line {
    position: absolute;
    top: 50%;
    left: 0;
    right: 0;
    height: 2px;
    background-color: #808080;
    opacity: 0.52941;
    transform: translateY(-50%) rotate(-45deg);
    transform-origin: center;
  }

  &--error {
    input {
      border-color: #ef4444;

      &:focus {
        border-color: #ef4444;
      }
    }
  }
}
</style>
