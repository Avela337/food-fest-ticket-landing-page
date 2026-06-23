<script setup>
import { ref, computed } from 'vue';
import { initialTickets } from './data/tickets';
import TicketCard from './components/TicketCard.vue';

// State Reactivity
const tickets = ref(initialTickets);
const favoritedIds = ref([]);
const maxPriceFilter = ref(800);

// Toggle Favorite logic block
const handleFavoriteToggle = (id) => {
  if (favoritedIds.value.includes(id)) {
    favoritedIds.value = favoritedIds.value.filter(favId => favId !== id);
  } else {
    favoritedIds.value.push(id);
  }
};

// Computed Properties for Stretch Goals (Filtering)
const filteredTickets = computed(() => {
  return tickets.value.filter(ticket => ticket.price <= maxPriceFilter.value);
});

// Computed Property to display dynamic interaction summary tracking stats
const totalFavorites = computed(() => favoritedIds.value.length);
</script>

<template>
  <div class="landing-container">
    <header class="hero-section">
      <h1>Cape Town Food Fest </h1>
      <p>Join us for a vibrant weekend of elite chefs, street treats, and live music!</p>
      
      <!-- Live Tracker Statistics -->
      <div class="tracker-badge">
        Saved Packages:  <strong>{{ totalFavorites }}</strong>
      </div>
    </header>

    <!-- Filters Section (Stretch Goal) -->
    <section class="filters">
      <label for="price-range">Max Budget: R{{ maxPriceFilter }}</label>
      <input 
        id="price-range" 
        type="range" 
        min="150" 
        max="800" 
        step="50" 
        v-model.number="maxPriceFilter"
      />
    </section>

    <!-- Render List Grid Dynamically -->
    <main class="tickets-grid">
      <TicketCard 
        v-for="ticket in filteredTickets" 
        :key="ticket.id"
        :ticket="ticket"
        :is-favorited="favoritedIds.includes(ticket.id)"
        @toggle-favorite="handleFavoriteToggle"
      />
    </main>
  </div>
</template>

<style>
.landing-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: sans-serif;
}
.hero-section {
  text-align: center;
  margin-bottom: 40px;
}
.tracker-badge {
  background-color: #f0f0f0;
  padding: 10px 20px;
  display: inline-block;
  border-radius: 30px;
  margin-top: 15px;
}
.filters {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin-bottom: 30px;
}
.tickets-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}
</style>
