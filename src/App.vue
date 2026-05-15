<script setup>
import { computed, onMounted, ref } from 'vue'

const API_URL = 'http://localhost:8080/api/mostrar'
const DECREMENT_API_BASE = 'http://localhost:8080/api/carrito/decrementar'
const DISCOUNT_THRESHOLD = 15
const DISCOUNT_RATE = 0.1

const products = ref([])
const cart = ref([])
const loading = ref(true)
const error = ref('')
const cartError = ref('')

const cartCount = computed(() => cart.value.reduce((sum, item) => sum + item.qty, 0))
const cartSubtotal = computed(() => cart.value.reduce((sum, item) => sum + item.price * item.qty, 0))
const cartDiscount = computed(() =>
  cartSubtotal.value > DISCOUNT_THRESHOLD ? cartSubtotal.value * DISCOUNT_RATE : 0
)
const cartTotal = computed(() => cartSubtotal.value - cartDiscount.value)
const productTypes = computed(() => [...new Set(products.value.map((item) => item.stype))])

function normalizeProduct(item) {
  return {
    id: Number(item.id),
    name: String(item.name ?? ''),
    stype: String(item.stype ?? ''),
    price: Number(item.price)
  }
}

async function fetchProducts() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(API_URL)

    if (!response.ok) {
      throw new Error(`Error ${response.status}: no se pudo obtener productos`)
    }

    const data = await response.json()

    if (!Array.isArray(data)) {
      throw new Error('La API no devolvio una lista valida')
    }

    products.value = data.map(normalizeProduct)
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Error desconocido al cargar productos'
  } finally {
    loading.value = false
  }
}

function addToCart(product) {
  cartError.value = ''
  const found = cart.value.find((item) => item.id === product.id)

  if (found) {
    found.qty += 1
    return
  }

  cart.value.push({ ...product, qty: 1 })
}

async function decrementCartItem(item) {
  cartError.value = ''

  try {
    const response = await fetch(`${DECREMENT_API_BASE}/${item.id}`, {
      method: 'POST'
    })

    if (!response.ok) {
      throw new Error(`Error ${response.status}: no se pudo decrementar`)
    }

    const index = cart.value.findIndex((cartItem) => cartItem.id === item.id)

    if (index === -1) {
      return
    }

    if (cart.value[index].qty <= 1) {
      cart.value.splice(index, 1)
      return
    }

    cart.value[index].qty -= 1
  } catch (err) {
    cartError.value = err instanceof Error ? err.message : 'No se pudo decrementar el producto'
  }
}

onMounted(fetchProducts)
</script>

<template>
  <main class="store-page">
    <header class="hero">
      <p class="eyebrow">Scack Store</p>
      <h1>Snacks listos para tu carrito</h1>
      <p class="hero-copy">
        Explora productos por tipo, revisa precios en tiempo real y agrega con un clic.
      </p>
      <div class="chips" v-if="productTypes.length">
        <span v-for="type in productTypes" :key="type">{{ type }}</span>
      </div>
    </header>

    <section class="layout">
      <div class="grid" v-if="!loading && !error">
        <article v-for="product in products" :key="product.id" class="card">
          <div class="card-top">
            <p class="product-type">{{ product.stype }}</p>
            <p class="product-id">#{{ product.id }}</p>
          </div>
          <h2>{{ product.name }}</h2>
          <div class="card-bottom">
            <p class="price">${{ product.price.toFixed(2) }}</p>
            <button @click="addToCart(product)">Agregar</button>
          </div>
        </article>
      </div>

      <div v-else-if="loading" class="state-message">Cargando productos...</div>
      <div v-else class="state-message error">{{ error }}</div>

      <aside class="cart">
        <h3>Carrito</h3>
        <p class="cart-summary">{{ cartCount }} productos</p>
        <p v-if="cartError" class="cart-error">{{ cartError }}</p>

        <ul v-if="cart.length" class="cart-list">
          <li v-for="item in cart" :key="item.id">
            <div>
              <p>{{ item.name }}</p>
              <small>{{ item.qty }} x ${{ item.price.toFixed(2) }}</small>
            </div>
            <div class="line-actions">
              <button class="decrement" @click="decrementCartItem(item)">-</button>
              <strong>${{ (item.qty * item.price).toFixed(2) }}</strong>
            </div>
          </li>
        </ul>

        <p v-else class="empty">Tu carrito está vacío.</p>

        <footer class="cart-total">
          <div class="total-row">
            <span>Subtotal</span>
            <strong>${{ cartSubtotal.toFixed(2) }}</strong>
          </div>
          <div class="total-row discount" v-if="cartDiscount > 0">
            <span>Ahorro (10%)</span>
            <strong>-${{ cartDiscount.toFixed(2) }}</strong>
          </div>
          <div class="total-row final">
            <span>Total a pagar</span>
            <strong>${{ cartTotal.toFixed(2) }}</strong>
          </div>
        </footer>
      </aside>
    </section>
  </main>
</template>
