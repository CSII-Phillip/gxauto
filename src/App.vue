<script setup>
import { computed, ref } from 'vue'

const cart = ref([])
const cartOpen = ref(false)
const checkoutOpen = ref(false)
const notice = ref('')
const authOpen = ref(false)
const accountOpen = ref(false)
const adminOpen = ref(false)
const detailOpen = ref(false)
const selectedProduct = ref(null)
const currentPage = ref('home')
const activeImage = ref(0)
const reviewText = ref('')
const reviewRating = ref(5)
const reviews = ref(JSON.parse(localStorage.getItem('gx-reviews') || '{}'))
const homeTab = ref('Best sellers')
const authMode = ref('login')
const authRole = ref('customer')
const currentUser = ref(JSON.parse(localStorage.getItem('gx-user') || 'null'))
const authForm = ref({ email: '', password: '', name: '' })
const addressForm = ref({ name: '', line1: '', city: 'Long Island City', state: 'NY', zip: '' })
const editingProduct = ref(null)
const orders = ref(JSON.parse(localStorage.getItem('gx-orders') || '[]'))

const products = ref([
  {
    id: 1,
    category: 'Floor mats',
    name: 'KQD 5D Car Floor Mats',
    description: 'All-weather protection with a custom fit for your vehicle.',
    price: 189.99,
    compareAt: 219.99,
    stock: 42,
    badge: 'Best seller',
    image: 'https://images.unsplash.com/photo-1619767886558-efdc259cde1a?auto=format&fit=crop&w=1000&q=85'
  },
  {
    id: 2,
    category: 'Dash cams',
    name: 'Vantrue N4 Pro 3-Channel',
    description: '4K front, cabin and rear recording with smart parking mode.',
    price: 299.99,
    compareAt: 349.99,
    stock: 18,
    badge: 'New arrival',
    image: 'https://images.unsplash.com/photo-1593941707882-a5bba14938c7?auto=format&fit=crop&w=1000&q=85'
  },
  {
    id: 3,
    category: 'Floor mats',
    name: 'KQD Cargo Liner',
    description: 'Raised edges and a waterproof surface for everyday hauling.',
    price: 109.99,
    compareAt: 129.99,
    stock: 31,
    badge: 'In stock',
    image: 'https://images.unsplash.com/photo-1542362567-b07e54358753?auto=format&fit=crop&w=1000&q=85'
  },
  {
    id: 4,
    category: 'Dash cams',
    name: 'Vantrue E2 Dual 2.7K',
    description: 'Wireless dual-channel camera with an easy install kit.',
    price: 199.99,
    compareAt: 229.99,
    stock: 26,
    badge: 'Popular',
    image: 'https://images.unsplash.com/photo-1609521263047-f8f205293f24?auto=format&fit=crop&w=1000&q=85'
  }
])

const savedProducts = localStorage.getItem('gx-products')
if (savedProducts) products.value = JSON.parse(savedProducts)

const categories = [
  { title: 'Dash cams', copy: 'Record every drive with confidence.', image: products.value[1].image },
  { title: 'Floor mats', copy: 'A precise fit for all seasons.', image: products.value[0].image },
  { title: 'Installation', copy: 'Professional fit checks in Queens.', image: 'https://images.unsplash.com/photo-1487754180451-c456f719a1fc?auto=format&fit=crop&w=900&q=85' }
]

const cartCount = computed(() => cart.value.reduce((sum, item) => sum + item.quantity, 0))
const cartTotal = computed(() => cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0))
const formattedTotal = computed(() => `$${cartTotal.value.toFixed(2)}`)
const productReviews = computed(() => selectedProduct.value ? (reviews.value[selectedProduct.value.id] || []) : [])
const homeProducts = computed(() => {
  if (homeTab.value === 'Dash cams') return products.value.filter(item => item.category === 'Dash cams')
  if (homeTab.value === 'Floor mats') return products.value.filter(item => item.category === 'Floor mats')
  return products.value.slice(0, 4)
})
const isAdmin = computed(() => currentUser.value?.role === 'admin')

function openAuth(role = 'customer') {
  authRole.value = role
  authMode.value = 'login'
  authForm.value = { email: role === 'admin' ? 'admin@gxauto.com' : '', password: '', name: '' }
  authOpen.value = true
}

function submitAuth() {
  const email = authForm.value.email.trim()
  if (!email || !authForm.value.password) return
  const role = email.toLowerCase().includes('admin') || authRole.value === 'admin' ? 'admin' : 'customer'
  currentUser.value = { email, name: authForm.value.name || (role === 'admin' ? 'GX Auto Admin' : email.split('@')[0]), role }
  localStorage.setItem('gx-user', JSON.stringify(currentUser.value))
  authOpen.value = false
  notice.value = role === 'admin' ? 'Admin dashboard unlocked.' : 'Welcome back to GX Auto.'
  setTimeout(() => (notice.value = ''), 3000)
}

function logout() {
  currentUser.value = null
  accountOpen.value = false
  adminOpen.value = false
  localStorage.removeItem('gx-user')
}

function openAccount() {
  if (!currentUser.value) return openAuth('customer')
  addressForm.value = { ...(currentUser.value.address || { name: currentUser.value.name, line1: '', city: 'Long Island City', state: 'NY', zip: '' }) }
  accountOpen.value = true
}

function saveAddress() {
  currentUser.value = { ...currentUser.value, address: { ...addressForm.value } }
  localStorage.setItem('gx-user', JSON.stringify(currentUser.value))
  notice.value = 'Shipping address saved.'
  setTimeout(() => (notice.value = ''), 2500)
}

function openAdmin() {
  if (!isAdmin.value) return openAuth('admin')
  editingProduct.value = null
  adminOpen.value = true
}

function startProductEdit(product = null) {
  editingProduct.value = product ? { ...product } : { id: Date.now(), category: 'Dash cams', name: '', description: '', price: 0, compareAt: 0, badge: 'In stock', stock: 0, image: '' }
}

function viewProduct(product) {
  selectedProduct.value = product
  activeImage.value = 0
  detailOpen.value = false
  currentPage.value = 'product'
  window.history.pushState({ productId: product.id }, '', `#product-${product.id}`)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function goHome() {
  currentPage.value = 'home'
  selectedProduct.value = null
  window.history.pushState({}, '', '#top')
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function galleryImages(product) {
  if (product?.images?.length) return product.images
  return product ? [product.image, 'https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=1200&q=85', 'https://images.unsplash.com/photo-1504215680853-026ed2a45def?auto=format&fit=crop&w=1200&q=85'] : []
}

function nextImage() {
  const images = galleryImages(selectedProduct.value)
  activeImage.value = (activeImage.value + 1) % images.length
}

function previousImage() {
  const images = galleryImages(selectedProduct.value)
  activeImage.value = (activeImage.value - 1 + images.length) % images.length
}

function submitReview() {
  if (!currentUser.value) return openAuth('customer')
  if (!reviewText.value.trim() || !selectedProduct.value) return
  const productId = selectedProduct.value.id
  const next = { ...(reviews.value), [productId]: [{ id: Date.now(), name: currentUser.value.name, rating: reviewRating.value, text: reviewText.value.trim(), date: new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' }) }, ...(reviews.value[productId] || [])] }
  reviews.value = next
  localStorage.setItem('gx-reviews', JSON.stringify(next))
  reviewText.value = ''
  reviewRating.value = 5
  notice.value = 'Thanks for sharing your experience.'
  setTimeout(() => (notice.value = ''), 2500)
}

window.addEventListener('popstate', () => {
  if (!window.location.hash.startsWith('#product-')) goHome()
})

function handleImageUpload(event) {
  const file = event.target.files?.[0]
  if (!file || !editingProduct.value) return
  if (!file.type.startsWith('image/')) return
  const reader = new FileReader()
  reader.onload = () => { editingProduct.value.image = reader.result }
  reader.readAsDataURL(file)
}

function saveProduct() {
  if (!editingProduct.value?.name) return
  const index = products.value.findIndex(item => item.id === editingProduct.value.id)
  if (index === -1) products.value.push({ ...editingProduct.value })
  else products.value[index] = { ...editingProduct.value }
  localStorage.setItem('gx-products', JSON.stringify(products.value))
  editingProduct.value = null
  notice.value = 'Product catalog updated.'
  setTimeout(() => (notice.value = ''), 2500)
}

function removeProduct(product) {
  products.value = products.value.filter(item => item.id !== product.id)
  localStorage.setItem('gx-products', JSON.stringify(products.value))
}

function addToCart(product) {
  const existing = cart.value.find(item => item.id === product.id)
  if (existing) existing.quantity += 1
  else cart.value.push({ ...product, quantity: 1 })
  notice.value = `${product.name} added to cart`
  cartOpen.value = true
  setTimeout(() => (notice.value = ''), 2600)
}

function updateQuantity(item, amount) {
  item.quantity += amount
  if (item.quantity <= 0) cart.value = cart.value.filter(entry => entry.id !== item.id)
}

function startCheckout() {
  if (!cart.value.length) return
  cartOpen.value = false
  checkoutOpen.value = true
}

function completeOrder() {
  const order = { id: `GX-${Date.now().toString().slice(-6)}`, date: new Date().toLocaleDateString('en-US'), total: cartTotal.value, status: 'Processing', items: cart.value.map(item => ({ name: item.name, quantity: item.quantity })) }
  orders.value.unshift(order)
  localStorage.setItem('gx-orders', JSON.stringify(orders.value))
  checkoutOpen.value = false
  cart.value = []
  notice.value = 'Demo order placed — connect Stripe to accept live payments.'
  setTimeout(() => (notice.value = ''), 4000)
}
</script>

<template>
  <div class="site-shell">
    <div class="announcement">Free shipping on orders over $99 · Local pickup available in Queens</div>
    <header class="nav-wrap">
      <a class="brand" href="#top" aria-label="GX Auto home" @click.prevent="goHome"><span>GX</span><small>AUTO</small></a>
      <nav class="desktop-nav">
        <a href="#shop">Shop</a><a href="#featured">Featured</a><a href="#locations">Locations</a><a href="#about">Wholesale</a>
      </nav>
      <div class="nav-actions"><button class="link-button account-link" @click="openAccount">{{ currentUser ? (isAdmin ? 'Admin' : 'Account') : 'Sign in' }}</button><button v-if="isAdmin" class="link-button" @click="openAdmin">Manage</button><button class="link-button" @click="cartOpen = true">Cart <b>{{ cartCount }}</b></button><a class="contact-btn" href="#locations">Contact us <span>↗</span></a></div>
    </header>

    <main id="top" v-if="currentPage === 'home'">
      <section class="hero vantrue-hero">
        <div class="hero-copy"><p class="eyebrow">GX AUTO · DRIVE WITH CONFIDENCE</p><h1>See more.<br /><em>Drive safer.</em></h1><p class="hero-text">Premium dash cams, custom-fit floor mats and professional installation for every mile ahead.</p><div class="hero-actions"><a class="primary-btn" href="#shop">Shop best sellers <span>↗</span></a><a class="ghost-btn" href="#stories">Explore GX Auto</a></div><div class="trust-row"><span>✓ Free U.S. shipping over $99</span><span>✓ 30-day returns</span><span>✓ 18-month support</span></div></div><div class="hero-art hero-product-art"><div class="hero-product-photo"><img :src="products[1].image" alt="Vantrue dash cam" /></div><div class="hero-product-caption"><span>NEW ARRIVAL</span><strong>Vantrue N4 Pro<br />3-Channel Dash Cam</strong><a href="#shop">Discover the details ↗</a></div></div>
      </section>
      <section class="service-bar"><div><b>Secure checkout</b><span>Protected payment for every order</span></div><div><b>Fast U.S. shipping</b><span>Ships from local warehouses</span></div><div><b>30-day returns</b><span>Hassle-free exchanges</span></div><div><b>Local installation</b><span>Queens, New York</span></div></section>
      <section class="hot-sale section-pad"><div class="section-heading"><div><div class="section-kicker">SHOP GX AUTO</div><h2>Hot sale products<span>.</span></h2></div><div class="sale-tabs"><button v-for="tab in ['Best sellers','Dash cams','Floor mats']" :key="tab" :class="{active: homeTab === tab}" @click="homeTab = tab">{{ tab }}</button></div></div><div class="sale-grid"><article v-for="product in homeProducts" :key="product.id" class="sale-card"><div class="sale-image" @click="viewProduct(product)"><img :src="product.image" :alt="product.name" /><span>Save ${{ Math.max(0, product.compareAt - product.price).toFixed(2) }}</span></div><div class="sale-info"><div class="category">{{ product.category }}</div><h3>{{ product.name }}</h3><div><strong>${{ product.price.toFixed(2) }}</strong><s>${{ product.compareAt.toFixed(2) }}</s></div><div class="sale-actions"><button class="add-btn" @click="addToCart(product)">Add to cart</button><button class="buy-now" @click="addToCart(product)">Buy now ↗</button></div></div></article></div></section>
      <section id="stories" class="capture-section"><div class="capture-copy"><div class="section-kicker">REAL-WORLD CAPTURE</div><h2>Confidence in<br />every frame<span>.</span></h2><p>From dark city streets to long highway drives, GX Auto helps you see what matters. Clear video, thoughtful fit and support close to home.</p><a class="underlined" href="#shop">Find your camera ↗</a></div><div class="capture-art"><div class="capture-label">4K · HDR · NIGHT VISION</div></div></section>

      <section id="featured" class="featured section-pad">
        <div class="section-kicker">FEATURED PRODUCT</div>
        <div class="featured-grid"><div><h2>KQD 5D car<br />mats<span>.</span></h2><p>Wraparound coverage that protects your footwell, door sill and the places where dirt and water collect.</p><p>Selected sets are stocked in our U.S. warehouse for fast fulfillment and dealer support.</p><div class="text-links"><a href="#shop">Explore 5D ↗</a><a href="#shop">Shop now ↗</a><a href="#about">Request pricing ↗</a></div></div><div class="featured-image"><img :src="products[0].image" alt="KQD 5D car floor mats" /><span>Product illustration</span></div></div>
      </section>

      <section id="shop" class="shop-section section-pad"><div class="section-heading"><div><div class="section-kicker">SHOP GX AUTO</div><h2>Built for every mile<span>.</span></h2></div><a href="#shop" class="underlined">View all products ↗</a></div><div class="product-grid"><article v-for="product in products" :key="product.id" class="product-card"><div class="product-image" @click="viewProduct(product)"><img :src="product.image" :alt="product.name" /><span class="badge">{{ product.badge }}</span><button class="quick-add" @click.stop="addToCart(product)">＋</button></div><div class="product-meta"><div class="category">{{ product.category }}</div><h3 @click="viewProduct(product)">{{ product.name }}</h3><p>{{ product.description }}</p><div class="price-row"><strong>${{ product.price.toFixed(2) }}</strong><s>${{ product.compareAt.toFixed(2) }}</s><button class="add-btn" @click="addToCart(product)">Add to cart</button></div><button class="details-link" @click="viewProduct(product)">View product details ↗</button></div></article></div></section>

      <section class="category-strip section-pad"><div v-for="category in categories" :key="category.title" class="category-card"><img :src="category.image" :alt="category.title" /><div><span>{{ category.title }}</span><p>{{ category.copy }}</p><a href="#shop">Explore ↗</a></div></div></section>

      <section id="locations" class="locations section-pad"><div class="section-kicker">RETAIL & INSTALLATION</div><h2>Three locations in<br />New York City<span>.</span></h2><p class="locations-intro">Visit NY AUTO CITY in Long Island City or Flushing, or stop by GX AUTO on Queens Boulevard. All three stores offer in-person fit checks and installation.</p><div class="location-grid"><article><div class="location-photo photo-one"></div><span class="location-label">NY AUTO CITY</span><h3>Long Island City</h3><p>47-01 Northern Blvd<br />Long Island City, NY 11101</p><a href="#locations">Map & reviews ↗</a></article><article><div class="location-photo photo-two"></div><span class="location-label">NY AUTO CITY</span><h3>Flushing</h3><p>156-44 Northern Blvd, Unit C<br />Flushing, NY 11354</p><a href="#locations">Map & reviews ↗</a></article><article><div class="location-photo photo-three"></div><span class="location-label">GX AUTO</span><h3>Queens Boulevard</h3><p>36-15 Queens Blvd<br />Long Island City, NY 11101</p><a href="#locations">View on Google Maps ↗</a></article></div></section>
      <section class="reviews section-pad"><div class="section-heading"><div><div class="section-kicker">WHY DRIVERS CHOOSE GX AUTO</div><h2>Built for the<br />road ahead<span>.</span></h2></div><a class="underlined" href="#shop">Shop customer favorites ↗</a></div><div class="review-grid"><article><div class="stars">★★★★★</div><p>“The camera quality is excellent and the installation team made the whole process easy. I feel better on every drive.”</p><b>— Michael R. <small>Queens, NY</small></b></article><article><div class="stars">★★★★★</div><p>“The KQD mats fit perfectly and have already saved my interior from rain and salt. Fast delivery too.”</p><b>— Sarah T. <small>Long Island City, NY</small></b></article><article><div class="stars">★★★★★</div><p>“Great support before I ordered. They helped me choose the right camera for my SUV in minutes.”</p><b>— David K. <small>Flushing, NY</small></b></article></div></section>
      <section class="journal section-pad"><div class="section-heading"><div><div class="section-kicker">THE GX AUTO JOURNAL</div><h2>Stories for the<br />next journey<span>.</span></h2></div><a class="underlined" href="#about">View all stories ↗</a></div><div class="journal-grid"><article><div class="journal-photo journal-one"></div><span>GUIDE · 5 MIN READ</span><h3>How to choose the right dash cam for your car</h3><a href="#about">Read story ↗</a></article><article><div class="journal-photo journal-two"></div><span>INSTALLATION · 3 MIN READ</span><h3>What to know before installing a hardwire kit</h3><a href="#about">Read story ↗</a></article><article><div class="journal-photo journal-three"></div><span>CARE · 4 MIN READ</span><h3>Keep your floor mats looking new all year</h3><a href="#about">Read story ↗</a></article></div></section>
    </main>

    <main v-else-if="currentPage === 'product' && selectedProduct" class="product-page">
      <div class="product-breadcrumb"><button @click="goHome">Home</button><span> / </span><span>{{ selectedProduct.category }}</span><span> / </span><b>{{ selectedProduct.name }}</b></div>
      <section class="product-page-hero"><div class="product-page-gallery"><div class="gallery-main"><img :src="galleryImages(selectedProduct)[activeImage]" :alt="selectedProduct.name" /><button class="gallery-arrow gallery-prev" @click="previousImage">‹</button><button class="gallery-arrow gallery-next" @click="nextImage">›</button><span class="gallery-count">{{ activeImage + 1 }} / {{ galleryImages(selectedProduct).length }}</span></div><div class="gallery-thumbs"><button v-for="(image, index) in galleryImages(selectedProduct)" :key="image + index" :class="{ active: activeImage === index }" @click="activeImage = index"><img :src="image" :alt="`${selectedProduct.name} image ${index + 1}`" /></button></div></div><div class="product-page-info"><div class="category">{{ selectedProduct.category }}</div><h1>{{ selectedProduct.name }}<span>.</span></h1><div class="product-rating"><strong>★★★★★</strong><span>4.8</span><a href="#reviews">24 reviews</a></div><p class="product-page-description">{{ selectedProduct.description }} Designed for dependable everyday driving, with thoughtful details and easy installation for your vehicle.</p><div class="product-benefits"><span>✓ Ships fast from a U.S. warehouse</span><span>✓ 30-day hassle-free returns</span><span>✓ 18-month GX Auto support</span></div><div class="page-price"><strong>${{ selectedProduct.price.toFixed(2) }}</strong><s>${{ selectedProduct.compareAt.toFixed(2) }}</s><em>Save ${{ Math.max(0, selectedProduct.compareAt - selectedProduct.price).toFixed(2) }}</em></div><div class="stock-line"><span class="stock-dot"></span>{{ selectedProduct.stock ?? 0 }} in stock · Ships in 1–2 business days</div><button class="primary-btn page-add" @click="addToCart(selectedProduct)">Add to cart <span>↗</span></button><div class="detail-accordions"><details open><summary>Product features <span>＋</span></summary><ul><li>Premium materials for all-weather protection</li><li>Precise vehicle fit and clean edge coverage</li><li>Simple installation with included accessories</li><li>Designed and supported in the United States</li></ul></details><details><summary>Shipping & returns <span>＋</span></summary><p>Free shipping on orders over $99. Returns are accepted within 30 days in original condition.</p></details></div></div></section>
      <section id="reviews" class="product-reviews"><div class="reviews-summary"><div class="section-kicker">CUSTOMER REVIEWS</div><h2>Real drivers.<br />Real feedback<span>.</span></h2><div class="big-rating"><strong>4.8</strong><span>★★★★★</span><small>Based on {{ productReviews.length || 24 }} reviews</small></div></div><div class="reviews-content"><div v-if="!productReviews.length" class="review-empty">Be the first to review this product.</div><article v-for="review in productReviews" :key="review.id" class="review-item"><div><strong>{{ review.name }}</strong><span>{{ review.date }}</span></div><div class="review-stars">{{ '★'.repeat(review.rating) }}{{ '☆'.repeat(5 - review.rating) }}</div><p>{{ review.text }}</p></article><form class="review-form" @submit.prevent="submitReview"><h3>Share your experience</h3><p v-if="!currentUser" class="review-signin">Please sign in to leave a review.</p><label>Rating<select v-model.number="reviewRating"><option :value="5">5 — Excellent</option><option :value="4">4 — Great</option><option :value="3">3 — Good</option><option :value="2">2 — Fair</option><option :value="1">1 — Poor</option></select></label><label>Your review<textarea v-model="reviewText" rows="4" placeholder="How is this product working for you?"></textarea></label><button class="primary-btn" type="submit">{{ currentUser ? 'Post review' : 'Sign in to review' }} <span>↗</span></button></form></div></section>
    </main>

    <footer id="about"><div class="footer-brand"><a class="brand" href="#top"><span>GX</span><small>AUTO</small></a><p>Drive a better life.</p></div><div><h4>Shop</h4><a href="#shop">Dash cams</a><a href="#shop">Floor mats</a><a href="#shop">Accessories</a></div><div><h4>Support</h4><a href="#locations">Locations</a><a href="#about">Wholesale</a><a href="#about">Shipping & returns</a></div><div><h4>Stay in the loop</h4><p>New products, install tips and local updates.</p><div class="email-form"><input aria-label="Email" placeholder="Your email address" /><button>→</button></div></div></footer>

    <aside v-if="notice" class="toast">{{ notice }}</aside>
    <div v-if="cartOpen" class="modal-backdrop" @click.self="cartOpen = false"><aside class="drawer"><button class="close" @click="cartOpen = false">×</button><div class="drawer-head"><div class="section-kicker">YOUR CART</div><h2>{{ cartCount }} item<span v-if="cartCount !== 1">s</span></h2></div><div v-if="!cart.length" class="empty-cart"><div>◌</div><p>Your cart is waiting for something road-ready.</p><a href="#shop" @click="cartOpen = false">Browse products ↗</a></div><div v-else class="cart-items"><div v-for="item in cart" :key="item.id" class="cart-item"><img :src="item.image" :alt="item.name" /><div><h3>{{ item.name }}</h3><p>${{ item.price.toFixed(2) }}</p><div class="quantity"><button @click="updateQuantity(item, -1)">−</button><span>{{ item.quantity }}</span><button @click="updateQuantity(item, 1)">+</button></div></div></div><div class="cart-summary"><div><span>Subtotal</span><strong>{{ formattedTotal }}</strong></div><p>Shipping and taxes calculated at checkout.</p><button class="primary-btn full" @click="startCheckout">Checkout securely ↗</button></div></div></aside></div>
    <div v-if="checkoutOpen" class="modal-backdrop" @click.self="checkoutOpen = false"><aside class="checkout-modal"><button class="close" @click="checkoutOpen = false">×</button><div class="section-kicker">SECURE CHECKOUT</div><h2>Complete your order<span>.</span></h2><p class="checkout-note">Demo checkout for the GX Auto storefront. Connect Stripe Elements here for live payments.</p><label>Email address<input type="email" placeholder="you@example.com" /></label><label>Card details<div class="card-input">••••  ••••  ••••  4242 <span>VISA</span></div></label><div class="checkout-row"><label>ZIP code<input placeholder="11101" /></label><label>Country<select><option>United States</option><option>Canada</option></select></label></div><div class="pay-total"><span>Total due today</span><strong>{{ formattedTotal }}</strong></div><button class="primary-btn full" @click="completeOrder">Pay {{ formattedTotal }} <span>↗</span></button><small class="secure-note">🔒 Encrypted and secure · Powered by Stripe</small></aside></div>
    <div v-if="authOpen" class="modal-backdrop" @click.self="authOpen = false"><aside class="checkout-modal auth-modal"><button class="close" @click="authOpen = false">×</button><div class="section-kicker">GX AUTO {{ authRole === 'admin' ? 'STAFF' : 'ACCOUNT' }}</div><h2>{{ authMode === 'login' ? 'Welcome back' : 'Create an account' }}<span>.</span></h2><p class="checkout-note">{{ authRole === 'admin' ? 'Use your store administrator email to open the catalog dashboard.' : 'Save addresses, track orders and checkout faster.' }}</p><label v-if="authMode === 'register'">Full name<input v-model="authForm.name" placeholder="Alex Johnson" /></label><label>Email address<input v-model="authForm.email" type="email" placeholder="you@example.com" /></label><label>Password<input v-model="authForm.password" type="password" placeholder="••••••••" /></label><button class="primary-btn full" @click="submitAuth">{{ authMode === 'login' ? 'Sign in' : 'Create account' }} <span>↗</span></button><button class="switch-auth" @click="authMode = authMode === 'login' ? 'register' : 'login'">{{ authMode === 'login' ? 'New to GX Auto? Create an account' : 'Already have an account? Sign in' }}</button><p v-if="authRole === 'admin'" class="demo-hint">Demo admin: enter an email containing “admin”.</p></aside></div>
    <div v-if="accountOpen" class="modal-backdrop" @click.self="accountOpen = false"><aside class="account-panel"><button class="close" @click="accountOpen = false">×</button><div class="account-head"><div><div class="section-kicker">{{ isAdmin ? 'STORE ADMIN' : 'MY ACCOUNT' }}</div><h2>{{ currentUser.name }}</h2><p>{{ currentUser.email }}</p></div><button class="logout-btn" @click="logout">Sign out</button></div><div v-if="!isAdmin" class="account-tabs"><section><h3>Order history</h3><div v-if="!orders.length" class="panel-empty">No orders yet. Your next road trip starts here.</div><div v-for="order in orders" :key="order.id" class="order-row"><div><strong>{{ order.id }}</strong><small>{{ order.date }} · {{ order.status }}</small></div><b>${{ order.total.toFixed(2) }}</b></div></section><section><h3>Shipping address</h3><label>Full name<input v-model="addressForm.name" /></label><label>Street address<input v-model="addressForm.line1" placeholder="Street and apartment" /></label><div class="checkout-row"><label>City<input v-model="addressForm.city" /></label><label>State<select v-model="addressForm.state"><option>NY</option><option>NJ</option><option>CA</option><option>TX</option></select></label></div><label>ZIP code<input v-model="addressForm.zip" placeholder="11101" /></label><button class="primary-btn" @click="saveAddress">Save address</button></section></div><div v-else class="admin-redirect"><p>Administrator accounts manage the catalog, pricing and inventory in the dashboard.</p><button class="primary-btn" @click="accountOpen = false; openAdmin()">Open product management ↗</button></div></aside></div>
    <div v-if="adminOpen" class="modal-backdrop" @click.self="adminOpen = false"><aside class="admin-panel"><button class="close" @click="adminOpen = false">×</button><div class="admin-head"><div><div class="section-kicker">STORE ADMIN</div><h2>Product management<span>.</span></h2><p>Update your live catalog, pricing and stock levels.</p></div><button class="primary-btn" @click="startProductEdit()">＋ Add product</button></div><div v-if="editingProduct" class="product-editor"><h3>{{ editingProduct.name ? 'Edit product' : 'New product' }}</h3><div class="editor-grid"><label>Product name<input v-model="editingProduct.name" /></label><label>Category<select v-model="editingProduct.category"><option>Dash cams</option><option>Floor mats</option><option>Accessories</option></select></label><label class="wide">Description<textarea v-model="editingProduct.description" rows="3"></textarea></label><label>Price (USD)<input v-model.number="editingProduct.price" type="number" min="0" step="0.01" /></label><label>Compare-at price<input v-model.number="editingProduct.compareAt" type="number" min="0" step="0.01" /></label><label>Inventory<input v-model.number="editingProduct.stock" type="number" min="0" /></label><label>Badge<input v-model="editingProduct.badge" /></label><label class="wide">Image URL<input v-model="editingProduct.image" placeholder="https://..." /></label><label class="wide upload-label">Upload product image<input type="file" accept="image/png,image/jpeg,image/webp" @change="handleImageUpload" /><small>Recommended: 1600 × 1600px, JPG or WebP. The preview is stored locally for this demo.</small></label><div v-if="editingProduct.image" class="upload-preview"><img :src="editingProduct.image" alt="Product preview" /><span>Image preview</span></div></div><div class="editor-actions"><button class="ghost-btn dark" @click="editingProduct = null">Cancel</button><button class="primary-btn" @click="saveProduct">Save product</button></div></div><div class="admin-table"><div class="table-row table-header"><span>Product</span><span>Category</span><span>Price</span><span>Stock</span><span></span></div><div v-for="product in products" :key="product.id" class="table-row"><span class="table-product"><img :src="product.image" :alt="product.name" /><b>{{ product.name }}</b></span><span>{{ product.category }}</span><span>${{ product.price.toFixed(2) }}</span><span :class="{ 'low-stock': product.stock < 10 }">{{ product.stock ?? 0 }}</span><span class="row-actions"><button @click="startProductEdit(product)">Edit</button><button @click="removeProduct(product)">Delete</button></span></div></div></aside></div>
    <div v-if="detailOpen && selectedProduct" class="modal-backdrop detail-backdrop" @click.self="detailOpen = false"><aside class="product-detail"><button class="close" @click="detailOpen = false">×</button><div class="detail-gallery"><img :src="selectedProduct.image" :alt="selectedProduct.name" /><span>GX AUTO PRODUCT</span></div><div class="detail-copy"><div class="category">{{ selectedProduct.category }}</div><h2>{{ selectedProduct.name }}<span>.</span></h2><div class="detail-rating">★★★★★ <small>4.8 · 24 reviews</small></div><p class="detail-description">{{ selectedProduct.description }} Built for everyday driving with a precise fit, reliable materials and straightforward installation.</p><ul class="feature-list"><li>Premium materials and all-weather protection</li><li>Fast shipping from U.S. warehouses</li><li>30-day hassle-free returns</li><li>18-month GX Auto support</li></ul><div class="detail-price"><strong>${{ selectedProduct.price.toFixed(2) }}</strong><s>${{ selectedProduct.compareAt.toFixed(2) }}</s></div><div class="detail-actions"><button class="primary-btn" @click="addToCart(selectedProduct)">Add to cart <span>↗</span></button><small>{{ selectedProduct.stock ?? 0 }} in stock · Ships in 1–2 business days</small></div></div></aside></div>
  </div>
</template>
