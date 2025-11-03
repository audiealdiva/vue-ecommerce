<template>
  <div :class="['app', pageClass]">
    <div class="card">
      <header class="card-header">
        <h1>E-Commerce</h1>
      </header>

      <section class="card-body" v-if="product">
        <div class="image-wrapper">
          <img :src="product.image" alt="Product Image" class="product-image" />
        </div>
        <div class="info">
          <h2 class="title">{{ product.title }}</h2>
          <p class="category">{{ product.category }}</p>
          <p class="desc">{{ product.description }}</p>
          <div class="price-tag">$ {{ product.price }}</div>
        </div>
      </section>

      <section v-else class="unavailable">
        <p>Product not available for this category</p>
      </section>

      <footer class="card-footer">
        <button @click="nextProduct" class="next-btn">Next Product</button>
      </footer>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      index: 1,
      product: null,
    };
  },
  computed: {
    pageClass() {
      if (!this.product) return "page-unavailable";
      if (this.product.category === "men's clothing") return "page-men";
      if (this.product.category === "women's clothing") return "page-women";
      return "page-unavailable";
    },
  },
  methods: {
    async fetchProduct() {
      try {
        const res = await fetch(`https://fakestoreapi.com/products/${this.index}`);
        const data = await res.json();

        if (data.category === "men's clothing" || data.category === "women's clothing") {
          this.product = data;
        } else {
          this.product = null;
        }
      } catch (err) {
        console.error(err);
        this.product = null;
      }
    },
    nextProduct() {
      this.index++;
      if (this.index > 20) this.index = 1;
      this.fetchProduct();
    },
  },
  mounted() {
    this.fetchProduct();
  },
};
</script>

<style>
:root {
  --men-bg: #e3f2fd;
  --men-primary: #004da5;
  --men-accent: #aad9ff;

  --women-bg: #fce4ec;
  --women-primary: #aa004a;
  --women-accent: #ffa1c0;

  --unavailable-bg: #f5f5f5;
  --unavailable-text: #666;
  --unavailable-border: #ccc;

  --text-dark: #222;
  --text-light: #fff;
  --shadow: 0 6px 18px rgba(0, 0, 0, 0.1);
  --radius: 16px;
  --transition: all 0.3s ease;
}

.app {
  font-family: 'Calibri', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  transition: var(--transition);
}

.page-men {
  background: var(--men-bg);
}

.page-men .card {
  border-top: 6px solid var(--men-primary);
  box-shadow: var(--shadow);
}

.page-men .title {
  color: var(--men-primary);
}

.page-men .next-btn {
  background: var(--men-primary);
}
.page-men .next-btn:hover {
  background: var(--men-accent);
}

.page-women {
  background: var(--women-bg);
}

.page-women .card {
  border-top: 6px solid var(--women-primary);
  box-shadow: var(--shadow);
}

.page-women .title {
  color: var(--women-primary);
}

.page-women .next-btn {
  background: var(--women-primary);
}
.page-women .next-btn:hover {
  background: var(--women-accent);
}

.page-unavailable {
  background: var(--unavailable-bg);
}

.page-unavailable .card {
  border: 2px dashed var(--unavailable-border);
  box-shadow: none;
}

.page-unavailable .unavailable {
  color: var(--unavailable-text);
  text-align: center;
  font-style: italic;
  padding: 20px;
}

.card {
  background: #fff;
  border-radius: var(--radius);
  max-width: 750px;
  width: 100%;
  min-height: 300px;
  overflow: hidden;
  transition: var(--transition);
  display: flex;
  flex-direction: column;
}

.card-header {
  text-align: center;
  padding: 16px;
  background: rgba(0, 0, 0, 0.05);
  font-size: 26px;
  font-weight: bold;
}

.card-body {
  padding: 20px;
  min-height: 450px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
}

.image-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 12px;
}

.product-image {
  width: 120px;
  height: 120px;
  object-fit: contain;
  border-radius: 8px;
  background: #fff;
  padding: 10px;
}

.info .title {
  font-size: 25px;
  font-weight: bold;
  margin-bottom: 6px;
}

.info .category {
  color: #444;
  font-weight: bold;
  margin-bottom: 6px;
  text-transform: capitalize;
}

.info .desc {
  font-size: 14px;
  color: #444;
  line-height: 1.4;
  margin-bottom: 12px;
  max-height: 150px;
  overflow-y: auto;
}

.price-tag {
  background: #333;
  color: white;
  display: inline-block;
  padding: 6px 12px;
  border-radius: 8px;
  font-weight: bold;
}

.card-footer {
  margin-top: auto;
  display: flex;
  justify-content: center;
  padding: 16px;
  background: rgba(0, 0, 0, 0.05);
}

.next-btn {
  background: #444;
  border: none;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: var(--transition);
}

.next-btn:hover {
  transform: scale(1.05);
  opacity: 0.9;
}
</style>
