<template>
  <v-container class="py-6">
    <div class="section-title">
      <span class="title-text">All Drinks</span>
    </div>

    <!-- overview -->
    <div class="overview-bar">
      <div class="overview-text">
        Browse drinks by category, base, or topping.
      </div>

      <div class="category-chips">
        <v-chip
          v-for="category in categoryOptions"
          :key="category"
          class="ma-1"
          :color="category === 'All' 
            ? (selectedCategory === 'All' ? '#C96B8A' : undefined)
            : getCategoryColor(category)"
          :variant="selectedCategory === category ? 'flat' : 'outlined'"
          @click="selectedCategory = selectedCategory === category ? 'All' : category"
        >
          {{ category }}
        </v-chip>
      </div>
    </div>

    <!-- filter controls -->
    <v-row class="mt-3 mb-4" dense>
      <v-col cols="12" md="4">
        <v-text-field
          v-model="search"
          label="Search drinks"
          prepend-inner-icon="mdi-magnify"
          variant="outlined"
          density="comfortable"
          hide-details
        />
      </v-col>

      <v-col cols="12" sm="6" md="2.5">
        <v-select
          v-model="selectedBase"
          :items="baseOptions"
          label="Base"
          variant="outlined"
          density="comfortable"
          hide-details
        />
      </v-col>

      <v-col cols="12" sm="6" md="2.5">
        <v-select
          v-model="selectedTopping"
          :items="toppingOptions"
          label="Topping"
          variant="outlined"
          density="comfortable"
          hide-details
        />
      </v-col>

      <v-col cols="12" md="3">
        <v-select
          v-model="sortBy"
          :items="[
            { title: 'Name (A-Z)', value: 'name-asc' },
            { title: 'Price (Low to High)', value: 'price-asc' },
            { title: 'Price (High to Low)', value: 'price-desc' }
          ]"
          item-title="title"
          item-value="value"
          label="Sort by"
          variant="outlined"
          density="comfortable"
          hide-details
        />
      </v-col>

      <v-col cols="12" md="auto" class="d-flex align-center">
        <v-btn
          variant="text"
          color="#C96B8A"
          prepend-icon="mdi-close-circle"
          @click="clearFilters"
        >
          Clear Filters
        </v-btn>
      </v-col>
    </v-row>

    <div class="results-count mb-3">
      Showing {{ filteredDrinks.length }} drink{{ filteredDrinks.length === 1 ? '' : 's' }}
    </div>

    <v-row class="mt-4" drinks-grid>
      <v-col
        v-for="drink in filteredDrinks"
        :key="drink.id"
        cols="12"
        sm="6"
        md="4"
        lg="3"
        class="drink-col"
      >
        <v-card
          class="drink-card"
          rounded="xl"
          elevation="4"
          role="button"
          tabindex="0"
          @click="openDrink(drink)"
          @keyup.enter="openDrink(drink)"
        >
          <v-btn
            class="fav-btn"
            icon
            size="small"
            variant="flat"
            @click.stop="toggleFavorite(drink.id)"
            @mousedown.stop
            :aria-label="isFavorite(drink.id) ? 'Unfavorite' : 'Favorite'"
          >
            <v-icon
              :icon="isFavorite(drink.id) ? 'mdi-heart' : 'mdi-heart-outline'"
              size="26"
            />
          </v-btn>

          <v-img :src="drink.image" height="170" contain class="drink-img" />

          <div class="card-chip-overlay">
            <v-chip
              size="small"
              :color="getCategoryColor(getCategory(drink))"
              variant="flat"
            >
              {{ getCategory(drink) }}
            </v-chip>
          </div>

          <v-card-title class="drink-title-row">
            <span class="drink-name">{{ drink.name }}</span>
            <span class="drink-price">${{ drink.price.toFixed(2) }}</span>
          </v-card-title>

          <!-- <v-card-subtitle class="drink-desc">
            {{ drink.description }}
          </v-card-subtitle> -->

          <v-card-text class="drink-details">
          <div class="detail-line">
            <v-icon size="18" class="detail-icon">mdi-cup</v-icon>
            <strong class="detail-value">{{ drink.base }}</strong>
          </div>

          <div class="detail-line">
            <v-icon size="18" class="detail-icon">mdi-circle</v-icon>
            <strong class="detail-value">{{ drink.topping }}</strong>
          </div>
        </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- dialog stays the same -->
    <v-dialog v-model="dialogOpen" max-width="600">
      <v-card rounded="xl" class="dialog-card">
        <v-btn
          class="dialog-x"
          icon
          variant="flat"
          size="medium"
          aria-label="Close dialog"
          @click="dialogOpen = false"
        >
          <v-icon icon="mdi-close" />
        </v-btn>

        <v-img :src="selected?.image" height="260" contain class="dialog-img" />

        <v-card-title class="text-h6 font-weight-bold">
          {{ selected?.name }}
        </v-card-title>

        <v-card-text>
          <div class="mb-2">{{ selected?.description }}</div>

          <v-list density="compact">
            <v-list-item>
              <template #prepend><v-icon>mdi-cup</v-icon></template>
              <v-list-item-title>Base</v-list-item-title>
              <v-list-item-subtitle>{{ selected?.base }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item>
              <template #prepend><v-icon>mdi-circle</v-icon></template>
              <v-list-item-title>Topping</v-list-item-title>
              <v-list-item-subtitle>{{ selected?.topping }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item>
              <template #prepend><v-icon>mdi-cash</v-icon></template>
              <v-list-item-title>Price</v-list-item-title>
              <v-list-item-subtitle>
                ${{ selected?.price?.toFixed(2) }}
              </v-list-item-subtitle>
            </v-list-item>
          </v-list>
        </v-card-text>

        <v-card-actions class="justify-end">
          <v-btn
            class="dialog-add-btn"
            color="#C96B8A"
            variant="flat"
            size="large"
            prepend-icon="mdi-cart-plus"
            rounded="lg"
            @click="addToCart(selected)"
          >
            Add to Cart
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useFavoritesStore } from '../stores/favoritesStore'
import { useDrinksStore } from '../stores/drinksStore'
import { useCartStore } from '../stores/cartStore'

const favoritesStore = useFavoritesStore()
const drinksStore = useDrinksStore()
const cartStore = useCartStore()

const dialogOpen = ref(false)
const selected = ref(null)

const search = ref('')
const selectedBase = ref('All')
const selectedTopping = ref('All')
const selectedCategory = ref('All')
const sortBy = ref('name-asc')

const isFavorite = favoritesStore.isFavorite
const toggleFavorite = favoritesStore.toggleFavorite
const drinks = drinksStore.drinks

function openDrink(drink) {
  selected.value = drink
  dialogOpen.value = true
}

function addToCart(drink) {
  cartStore.add(drink, 1)
  dialogOpen.value = false
}

const baseOptions = computed(() => [
  'All',
  ...new Set(drinks.map(drink => drink.base))
])

const toppingOptions = computed(() => [
  'All',
  ...new Set(drinks.map(drink => drink.topping))
])

const categoryOptions = computed(() => [
  'All',
  ...new Set(drinks.map(drink => {
    if (drink.base.toLowerCase().includes('fruit')) return 'Fruit Tea'
    if (drink.base.toLowerCase().includes('matcha')) return 'Matcha'
    if (drink.base.toLowerCase().includes('green')) return 'Green Tea'
    return 'Milk Tea'
  }))
])

function getCategory(drink) {
  if (drink.base.toLowerCase().includes('fruit')) return 'Fruit Tea'
  if (drink.base.toLowerCase().includes('matcha')) return 'Matcha'
  if (drink.base.toLowerCase().includes('green')) return 'Green Tea'
  return 'Milk Tea'
}

const filteredDrinks = computed(() => {
  let result = drinks.filter(drink => {
    const matchesSearch = drink.name.toLowerCase().includes(search.value.toLowerCase())
    const matchesBase = selectedBase.value === 'All' || drink.base === selectedBase.value
    const matchesTopping =
      selectedTopping.value === 'All' || drink.topping === selectedTopping.value
    const matchesCategory =
      selectedCategory.value === 'All' || getCategory(drink) === selectedCategory.value

    return matchesSearch && matchesBase && matchesTopping && matchesCategory
  })

  if (sortBy.value === 'price-asc') {
    result = [...result].sort((a, b) => a.price - b.price)
  } else if (sortBy.value === 'price-desc') {
    result = [...result].sort((a, b) => b.price - a.price)
  } else if (sortBy.value === 'name-asc') {
    result = [...result].sort((a, b) => a.name.localeCompare(b.name))
  }

  return result
})

function getCategoryColor(category) {
  switch (category) {
    case 'Fruit Tea':
      return '#FF6B6B' // red
    case 'Green Tea':
      return '#2E7D32' // darker green
    case 'Milk Tea':
      return '#964B00' // brown
    default:
      return '#C96B8A'
  }
}

function clearFilters() {
  search.value = ''
  selectedBase.value = 'All'
  selectedTopping.value = 'All'
  selectedCategory.value = 'All'
  sortBy.value = 'name-asc'
}
</script>

<style scoped>
.section-title {
  display: inline-block;
  margin-bottom: 12px;
}

.title-text {
  font-size: 1.5rem;
  font-weight: 700;
  padding-bottom: 6px;
  border-bottom: 3px solid #C96B8A; /* underline */
}

.drink-card{
  position: relative;
  max-width: 900px;
  margin: 0 auto;
  cursor: pointer;
  transition: transform 140ms ease, box-shadow 140ms ease;
}

.drink-card:hover{
  transform: translateY(-3px);
  box-shadow: 0 14px 28px rgba(0,0,0,0.14);
}

.drink-img :deep(.v-img__img) {
  padding-top: 16px;
}

.fav-btn{
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 3;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(6px);
}

.fav-btn :deep(.v-icon){
  color: #C96B8A;
}

/* match HomeView hierarchy sizes */
.drink-title-row{
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  padding-bottom: 2px;
}

.drink-name{
  font-size: 1.35rem;
  font-weight: 800;
  line-height: 1.15;
  color: rgba(0,0,0,0.88);
}

.drink-price{
  font-size: 1.2rem;
  font-weight: 800;
  color: rgba(0,0,0,0.78);
  white-space: nowrap;
}

.drink-desc{
  margin-top: 2px;
  font-size: 0.98rem;
  color: rgba(0,0,0,0.62);
}

.drink-details{
  margin-top: 6px;
  padding-top: 10px;
  border-top: 1px solid rgba(0,0,0,0.08);
}

.detail-line{
  display: flex;
  align-items: baseline;
  gap: 6px;
  font-size: 0.95rem;
  color: rgba(0,0,0,0.70);
  line-height: 1.4;
}

.detail-label{
  color: rgba(0,0,0,0.55);
}

.detail-value{
  color: rgba(0,0,0,0.78);
}

/* dialog */
.dialog-card {
  position: relative;
}

.dialog-img :deep(.v-img__img) {
  padding-top: 16px;
}

.dialog-x{
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 5;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(6px);
  color: #C96B8A;
}

.overview-bar {
  margin-top: 16px;
  margin-bottom: 14px;
}

.overview-text {
  font-size: 0.98rem;
  color: rgba(0, 0, 0, 0.68);
  margin-bottom: 10px;
}

.category-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.results-count {
  font-size: 0.95rem;
  font-weight: 600;
  color: rgba(0, 0, 0, 0.65);
}

.detail-line {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.95rem;
  color: rgba(0,0,0,0.70);
  line-height: 1.4;
}

/* .detail-icon {
  color: #C96B8A; 
  opacity: 0.9;
} */

.card-chip-overlay {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 2;
}

.drinks-grid {
  margin-top: 12px;
}

.drink-col {
  padding: 12px;
}

</style>