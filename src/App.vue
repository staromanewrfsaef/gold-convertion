<template>
  <div class="app-bg">
    <div class="calculator-card">
      <h1>Gold & Silver Calculator</h1>
      <div class="form-group">
        <label>Select Metal</label>
        <select v-model="metal">
          <option value="gold">Gold</option>
          <option value="silver">Silver</option>
        </select>
      </div>
      <div class="form-group">
        <label>Purity (%)</label>
        <input type="number" v-model.number="purity" />
      </div>
      <div class="form-group">
        <label>Weight (grams)</label>
        <input type="number" v-model.number="grams" />
      </div>
      <div class="form-group">
        <label>Making / Designing Charge (₱)</label>
        <input type="number" v-model.number="makingCharge" />
      </div>
      <button @click="calculatePrice">Calculate</button>
      <div v-if="totalPrice" class="result">
        Total Price<br />
        <span>₱{{ totalPrice.toFixed(2) }}</span>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: "App",
  data() {
    return {
      metal: "gold",
      purity: 0,
      grams: 0,
      makingCharge: 0,
      totalPrice: null,
      metalPrices: {
        gold: 3000,
        silver: 50,
      },
      taxRate: 0.12,
    };
  },
  methods: {
    calculatePrice() {
      const basePrice =
        (this.metalPrices[this.metal] * this.purity * this.grams) / 100;
      const tax = basePrice * this.taxRate;
      this.totalPrice = basePrice + this.makingCharge + tax;
    },
  },
};
</script>
<style scoped>
.app-bg {
  width: 100vw;
  height: 100vh;
  background-image: url('./assets/bg39.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
}
.calculator-card {
  width: 360px;
  padding: 30px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.88);
  backdrop-filter: blur(6px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.25);
  text-align: center;
}
h1 {
  margin-bottom: 20px;
  font-size: 22px;
  color: #b8860b;
}
.form-group {
  text-align: left;
  margin-bottom: 15px;
}
input,
select {
  width: 100%;
  padding: 10px 12px;
  margin-top: 6px;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 14px;
  outline: none;
  transition: all 0.2s ease;
}
input:focus,
select:focus {
  border-color: #b8860b;
  box-shadow: 0 0 0 2px rgba(184, 134, 11, 0.2);
}
/* Button */
button {
  width: 100%;
  margin-top: 10px;
  padding: 12px;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: bold;
  color: white;
  background: linear-gradient(135deg, #d4af37, #b8860b);
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(184, 134, 11, 0.4);
}
.result {
  margin-top: 20px;
  font-size: 16px;
  color: #444;
}
.result span {
  display: block;
  margin-top: 5px;
  font-size: 22px;
  font-weight: bold;
  color: #2c3e50;
}
</style>

<style>
html,
body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}
</style>
