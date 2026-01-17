<template>
  <div class="card">
    <div class="card-image">
      <img :src="image" :alt="title" />
    </div>
    <div class="card-content">
      <h3 class="card-title">{{ title }}</h3>
      <p class="card-description">
        {{ description }}
      </p>
      <div class="card-actions">
        <button class="btn-details" @click="showDetails">
          <slot>Show Details</slot>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps(['image', 'title', 'description'])

const emit = defineEmits(['showDetails'])

function showDetails() {
  emit('showDetails', { t: props.title, d: props.description })
}
</script>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.card-image {
  width: 100%;
  height: 200px;
  overflow: hidden;
  background: #f0f0f0;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: 0.3s ease;
}

.card-content {
  padding: 20px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.card-title {
  margin: 0 0 12px 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: #333;
}

.card-description {
  margin: 0 0 16px 0;
  color: #666;
  line-height: 1.6;
  flex: 1;
}

.card-actions {
  margin-top: auto;
}

.btn-details {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 500;
  transition: background 0.3s ease;
  width: 100%;
}

.btn-details:hover {
  background: #357abd;
}

.btn-details:active {
  transform: scale(0.98);
}
</style>
