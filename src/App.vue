<template>
  <div>
    <h1>Calculadora</h1>

    <input type="number" v-model.number="num1" placeholder="Número 1">

    <select v-model="operacao">
      <option value="+">+</option>
      <option value="-">-</option>
      <option value="*">*</option>
      <option value="/">/</option>
    </select>

    <input type="number" v-model.number="num2" placeholder="Número 2">

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return {
      num1: 0,
      num2: 0,
      operacao: '+'
    }
  },
  computed: {
    resultado() {
      switch (this.operacao) {
        case '+': return this.num1 + this.num2;
        case '-': return this.num1 - this.num2;
        case '*': return this.num1 * this.num2;
        case '/': return this.num2 !== 0 ? this.num1 / this.num2 : 'Erro';
      }
    }
  }
}
</script>
