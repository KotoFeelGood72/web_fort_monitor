<script setup lang="ts">
import { computed } from 'vue';

interface Props {
  placeholder: string;
  modelValue: string;
  error?: boolean;
  type?: string;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void;
}>();

const localValue = computed({
  get: () => props.modelValue,
  set: (value: string) => emit('update:modelValue', value)
})

</script>

<template>
  <div class="input-container" :class="{ 'input-container--error': error }">
    <input :type="type ?? 'text'" :placeholder="placeholder" v-model="localValue" />
  </div>
</template>


<style scoped lang="scss">

</style>
