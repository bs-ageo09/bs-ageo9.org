<template>
  <div class="loading-indicator" role="status" aria-live="polite">
    <span class="loading-indicator__spinner" aria-hidden="true"/>
    <span class="loading-indicator__text">{{ text }}</span>
  </div>
</template>

<script setup>
defineProps({
  text: {
    type: String,
    default: '読み込み中…',
  },
})
</script>

<style>
.loading-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 10px 20px;
  color: #556b2f;
}

.loading-indicator__spinner {
  width: 18px;
  height: 18px;
  border: 3px solid #d8e6d8;
  border-top-color: #006400;
  border-radius: 50%;
  animation: loading-indicator-spin 0.8s linear infinite;
}

@media (prefers-reduced-motion: reduce) {
  .loading-indicator__spinner {
    animation-duration: 2.4s;
  }
}

@keyframes loading-indicator-spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
