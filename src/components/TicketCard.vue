<script setup>
// Define strict component prop structure
defineProps({
  ticket: {
    type: Object,
    required: true
  },
  isFavorited: {
    type: Boolean,
    default: false
  }
});


const emit = defineEmits(['toggle-favorite']);
</script>

<template>
  
  <div :class="['ticket-card', { 'featured-style': ticket.isFeatured }]">
    <div v-if="ticket.isFeatured" class="featured-badge"> Most Popular</div>
    
    <h3>{{ ticket.name }}</h3>
    <p class="price">R{{ ticket.price }}</p>
    <p class="description">{{ ticket.description }}</p>
    
    <ul class="benefits-list">
      <li v-for="(benefit, index) in ticket.benefits" :key="index">
         {{ benefit }}
      </li>
    </ul>

    <!-- Flexible card actions using event emits -->
    <div class="card-actions">
      <button 
        @click="emit('toggle-favorite', ticket.id)" 
        :class="['fav-btn', { favorited: isFavorited }]"
      >
        {{ isFavorited ? ' Favorited' : ' Add to Favorites' }}
      </button>
      
      
      <button class="cta-btn">Buy Now</button>
    </div>
  </div>
</template>

<style scoped>
.ticket-card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 24px;
  background-color: #fff;
  transition: transform 0.2s, box-shadow 0.2s;
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.ticket-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}
.featured-style {
  border: 3px solid #ff5722;
  box-shadow: 0 4px 15px rgba(255, 87, 34, 0.2);
}
.featured-badge {
  position: absolute;
  top: -12px;
  right: 20px;
  background-color: #ff5722;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
}

.fav-btn.favorited {
  background-color: #ffebee;
  color: #e91e63;
  border-color: #e91e63;
}
</style>
