<template>
  <div class="app">
    <HeaderTitle :title="headerTitle" />

    <div class="tabs-container">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        class="tab-button"
        :class="{ active: activeTab === tab.id }"
        @click="activeTab = tab.id"
      >
        {{ tab.label }}
      </button>
    </div>

    <div class="cards-container">
      <Card
        v-for="item in getCurrentItems()"
        :key="item.id"
        :image="item.image"
        :description="item.description"
        :title="item.title"
        @showDetails="showDetails"
      >
        <span v-if="activeTab == 'products'">View Product</span>
        <span v-else-if="activeTab == 'attractions'">View Attractions</span>
      </Card>
    </div>

    <p>
      {{ showTitle }}
    </p>
    <p>
      {{ showDesc }}
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import HeaderTitle from './components/HeaderTitle.vue'
import Card from '@/components/CardItem.vue'

import product1 from '@/assets/images/products/1.jpg'
import product2 from '@/assets/images/products/2.jpg'
import product3 from '@/assets/images/products/3.jpg'
import product4 from '@/assets/images/products/4.jpg'

import tourist1 from '@/assets/images/attractions/1.jpg'
import tourist2 from '@/assets/images/attractions/2.jpg'
import tourist3 from '@/assets/images/attractions/3.jpg'
import tourist4 from '@/assets/images/attractions/4.jpg'

import user1 from '@/assets/images/users/1.jpg'
import user2 from '@/assets/images/users/2.jpg'
import user3 from '@/assets/images/users/3.jpg'
import user4 from '@/assets/images/users/4.jpg'

const headerTitle = ref('Header title')

const tabs = [
  { id: 'products', label: 'Product' },
  { id: 'attractions', label: 'Tourist Attractions' },
  { id: 'profiles', label: 'Profiles' },
]

const products = [
  {
    id: 1,
    title: 'Wireless Headphones',
    description:
      'Premium quality wireless headphones with noise cancellation and long battery life.',
    image: product1,
  },
  {
    id: 2,
    title: 'Smart Watch',
    description: 'Feature-rich smartwatch with health tracking, notifications, and stylish design.',
    image: product2,
  },
  {
    id: 3,
    title: 'Laptop Stand',
    description: 'Ergonomic aluminum laptop stand for better posture and workspace organization.',
    image: product3,
  },
  {
    id: 4,
    title: 'USB-C Hub',
    description: 'Multi-port USB-C hub with HDMI, USB 3.0, and SD card reader support.',
    image: product4,
  },
]

const attractions = [
  {
    id: 1,
    title: 'Eiffel Tower',
    description:
      'Iconic iron lattice tower located in Paris, France. A symbol of romance and engineering marvel.',
    image: tourist1,
  },
  {
    id: 2,
    title: 'Great Wall of China',
    description: 'Ancient fortification stretching thousands of kilometers across northern China.',
    image: tourist2,
  },
  {
    id: 3,
    title: 'Taj Mahal',
    description:
      'Beautiful white marble mausoleum in India, one of the Seven Wonders of the World.',
    image: tourist3,
  },
  {
    id: 4,
    title: 'Machu Picchu',
    description: 'Ancient Incan citadel set high in the Andes Mountains of Peru.',
    image: tourist4,
  },
]

const profiles = [
  {
    id: 1,
    title: 'Sarah Johnson',
    description: 'Travel blogger and photographer. Exploring the world one destination at a time.',
    image: user1,
  },
  {
    id: 2,
    title: 'Michael Chen',
    description:
      'Tech entrepreneur and startup advisor. Passionate about innovation and technology.',
    image: user2,
  },
  {
    id: 3,
    title: 'Emma Williams',
    description: 'Chef and cookbook author. Sharing culinary adventures and delicious recipes.',
    image: user3,
  },
  {
    id: 4,
    title: 'David Martinez',
    description: 'Fitness coach and wellness advocate. Helping people achieve their health goals.',
    image: user4,
  },
]

const activeTab = ref('products')

function getCurrentItems() {
  switch (activeTab.value) {
    case 'products':
      return products
    case 'attractions':
      return attractions
    default:
      return profiles
  }
}

const showTitle = ref('')
const showDesc = ref('')

function showDetails(info) {
  showTitle.value = info.t
  showDesc.value = info.d
}

// function getButtonText() {
//   switch (activeTab.value) {
//     case 'products':
//       return 'View Details'
//     case 'attractions':
//       return 'Add to favotire'
//     default:
//       return 'View User'
//   }
// }
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.tabs-container {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.tab-button {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  padding: 12px 30px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.tab-button:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.tab-button.active {
  background: white;
  color: #667eea;
  border-color: white;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 25px;
  max-width: 1400px;
  margin: 0 auto;
}

/* Transition animations */
.fade-enter-active,
.fade-leave-active {
  transition:
    opacity 0.4s ease,
    transform 0.4s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(20px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}

.btn-action {
  background: #667eea;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
  width: 100%;
}

.btn-action:hover {
  background: #5568d3;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn-action:active {
  transform: scale(0.98);
}

/* Responsive design */
@media (max-width: 768px) {
  .app-title {
    font-size: 2rem;
  }

  .cards-container {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .tab-button {
    padding: 10px 20px;
    font-size: 0.9rem;
  }
}
</style>
