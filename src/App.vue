<template>
  <div :class="['app', pageClass]">
    <div class="card">
      <div v-if="loading" class="loading-overlay">
        <div class="spinner"></div>
      </div>

      <section class="card-body" v-if="product">
        <div class="image-wrapper">
          <img :src="product.image" alt="Product Image" class="product-image" />
        </div>

        <div class="info">
          <div class="info-header">
            <h2 class="title">{{ product.title }}</h2>
            <div class="category-row">
              <p class="category">{{ product.category }}</p>
              <span class="rating">
                <span class="rating-text">{{ product.rating.rate }}/5</span>
                <div class="rating-dots">
                  <div
                    v-for="(dot, index) in 5"
                    :key="index"
                    class="dot"
                    :style="getDotStyle(index)"
                  ></div>
                </div>
              </span>
            </div>
          </div>

          <hr class="divider" />

          <div class="info-body">
            <p class="desc">{{ product.description }}</p>
          </div>

          <hr class="divider" />

          <div class="info-footer">
            <div class="price-tag">$ {{ product.price }}</div>
            <div class="buttons">
              <button class="buy-btn">Buy Now</button>
              <button @click="nextProduct" class="next-btn">Next Product</button>
            </div>
          </div>
        </div>
      </section>

      <section v-else class="unavailable">
        <p>This product is unavailable to show</p>
        <button @click="nextProduct" class="next-btn center-btn">Next Product</button>
      </section>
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
      loading: false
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
      this.loading = true;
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
      } finally {
        this.loading = false;
      }
    },
    nextProduct() {
      this.index++;
      if (this.index > 20) this.index = 1;
      this.fetchProduct();
    },
    getDotStyle(index) {
      if (!this.product || !this.product.rating) return {};

      const rate = this.product.rating.rate;
      const fullDots = Math.floor(rate);
      const partial = rate - fullDots;

      if (index < fullDots) {
        return { background: this.product.category.includes("women") ? "var(--women-primary)" : "var(--men-primary)" };
      } else if (index === fullDots && partial > 0) {
        const color = this.product.category.includes("women") ? "var(--women-primary)" : "var(--men-primary)";
        return {
          background: `linear-gradient(to right, ${color} ${partial * 100}%, #ddd ${partial * 100}%)`,
        };
      } else {
        return { background: "#ddd" };
      }
    }
  },
  mounted() {
    this.fetchProduct();
  },
};
</script>

<style>
:root {
  --men-accent: #d6e6ff;
  --men-primary: #002772;

  --women-accent: #fde2ff;
  --women-primary: #720060;

  --unavailable-accent: #dcdcdc;
  --unavailable-primary: #1e1e1e;

  --text-dark: #3f3f3f;
  --text-light: #ffffff;
  --gray: #dcdcdc;
  --white: #ffffff;
  --shadow: 0 6px 18px #dcdcdc;
  --radius: 12px;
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
  background: linear-gradient(to bottom, var(--men-accent) 70%, #ffffff 30%);
}

.page-men .title {
  color: var(--men-primary);
}

.page-men .buy-btn {
  background: var(--men-primary);
}

.page-men .buy-btn:hover {
  background: var(--men-accent);
}

.page-men .next-btn {
  background: #ffffff;
  color: var(--men-primary);
  border: 3px solid var(--men-primary);
}

.page-men .next-btn:hover {
  background: var(--men-accent);
}

.page-women {
  background: linear-gradient(to bottom, var(--women-accent) 70%, #ffffff 30%);
}

.page-women .title {
  color: var(--women-primary);
}

.page-women .buy-btn {
  background: var(--women-primary);
}

.page-women .buy-btn:hover {
  background: var(--women-accent);
}

.page-women .next-btn {
  background: #ffffff;
  color: var(--women-primary);
  border: 3px solid var(--women-primary);
}

.page-women .next-btn:hover {
  background: var(--women-accent);
}

.page-unavailable {
  background: linear-gradient(to bottom, var(--unavailable-accent) 70%, #ffffff 30%);
}

.page-unavailable .unavailable {
  color: var(--unavailable-primary);
  text-align: center;
  font-size: 25px;
  padding: 20px;
}

.page-unavailable .next-btn {
  background: #ffffff;
  color: var(--unavailable-primary);
  border: 3px solid var(--unavailable-primary);
}

.page-unavailable .next-btn:hover {
  background: var(--unavailable-accent);
}

.card {
  background: #fff;
  border-radius: var(--radius);
  max-width: 80%;
  width: 100%;
  height: 600px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: var(--transition);
  padding: 20px;
}

.loading-overlay {
  position: absolute;
  inset: 0;
  background: rgba(255, 255, 255, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10;
  border-radius: var(--radius);
}

.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #ccc;
  border-top-color: var(--men-primary);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.card-body {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  width: 100%;
  flex: 1;
}

.unavailable {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: var(--unavailable-primary);
  padding: 20px;
  box-sizing: border-box;
}

.unavailable .next-btn {
  flex: none;
  width: 40%;
  padding: 14px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

.image-wrapper {
  flex: 0 0 35%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.product-image {
  width: 100%;
  max-width: 250px;
  height: auto;
  object-fit: contain;
  border-radius: 8px;
  background: #fff;
  padding: 10px;
}

.info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  margin-right: 20px;
  height: 100%;
}

.info-header {
  flex-shrink: 0;
}

.info-body {
  flex: 1;
  overflow-y: auto;
}

.info-footer {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  margin-top: 10px;
}

.info .title {
  font-size: 30px;
  font-weight: bold;
  margin-bottom: 40px;
}

.category-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.category-row .category {
  font-weight: bold;
  color: var(--text-dark);
  margin: 0;
  line-height: 1;
}

.rating {
  display: flex;
  align-items: center;
  gap: 6px;
  line-height: 1;
}

.rating-text {
  font-size: 16px;
  font-weight: bold;
  color: var(--text-dark);
  line-height: 1;
}

.rating-dots {
  display: flex;
  align-items: center;
  gap: 4px;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--gray);
  transition: background 0.3s ease;
}

.info .desc {
  font-size: 20px;
  color: #444;
  line-height: 1.4;
  margin-bottom: 12px;
  max-height: 400px;
  overflow-y: auto;
}

.price-tag {
  font-size: 25px;
  font-weight: bold;
}

.page-men .price-tag {
  color: var(--men-primary);
}

.page-women .price-tag {
  color: var(--women-primary);
}

.divider {
  border: none;
  border-bottom: 2px solid var(--gray);
  margin: 0 0 12px;
}

.buttons {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  width: 100%; 
}

.buttons button {
  flex: 1;
}

.buy-btn,
.next-btn {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  color: var(--white);
  cursor: pointer;
  transition: var(--transition);
}
</style>
