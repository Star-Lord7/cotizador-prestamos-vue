<script setup>
  import { ref, computed, watch } from 'vue';
  import Header from './components/Header.vue';
  import Button from './components/Button.vue';
  import { calcularTotal } from './helpers';

  //Estados en Vue con "ref"
  const cantidad = ref(10000); // Estado para la cantidad del préstamo
  const meses = ref(6); // Estado para la duración del préstamo en meses
  const total = ref(0); // Estado para el total a pagar

  // Constantes para el rango del input
  const MIN = 0;
  const MAX = 20000;
  const STEP = 100;

  // Función para formatear el valor del dinero
  const formatearDinero = (valor) => {
    const formatter = new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: 'USD',
    });
    return formatter.format(valor);
  }

  //"watch" nos ayuda para reaccionar a cambios en los estados
  watch([cantidad, meses], () => {
    total.value = calcularTotal(cantidad.value, meses.value);
  })

  //Función para obtener el pago mensual
  const pagoMensual = computed(() => {
    return total.value / meses.value;
  })

  // Función para manejar el cambio en el decremento
  const handleChangeDecremento = () => {
    const valor = cantidad.value - STEP;
    if (valor < MIN) {
        alert('Cantidad no Valida')
        return;
    }
    cantidad.value = valor;
  }

  // Función para manejar el cambio en el incremento
  const handleChangeIncremento = () => {
    const valor = cantidad.value + STEP;
    if (valor > MAX) {
        alert('Cantidad no Valida')
        return;
    }
    cantidad.value = valor;
  }

</script>

<template>
  <div class="my-20 max-w-lg mx-auto bg-white shadow p-10">
    <img
      class="mx-auto w-20 h-20 mb-10"
      src="./assets/vue.svg"
      alt="Logo Cotizador de Prestamos"
    />

    <Header />

    <div class="flex justify-between mt-10">
      <Button
        :operador="'-'"
        :fn="handleChangeDecremento"
      />

      <Button
        :operador="'+'"
        @fn="handleChangeIncremento"
      />
    </div>

    <div class="my-5">
      <input 
        type="range"
        class="w-full bg-gray-200 accent-lime-500 hover:accent-lime-600"
        :min="MIN"
        :max="MAX"
        :step="STEP"
        v-model.number="cantidad"
      ></input>
      <p class="text-center font-extrabold text-5xl text-indigo-600">{{ formatearDinero(cantidad) }}</p>
      <h2 class="text-2xl font-extrabold text-gray-500 text-center">
        <select 
          class="w-full bg-white border border-gray-300 rounded-lg text-center text-xl font-bold text-gray-500 mt-6"
          v-model.number="meses"
        >
          <option value="6">6 Meses</option>
          <option value="12">12 Meses</option>
          <option value="24">24 Meses</option>
        </select>
      </h2>
    </div>
    <div v-if="total" class="my-5 space-y-3 bg-gray-300 p-5">
      <h2 class="text-2xl font-extrabold text-gray-600 text-center">
        Resumen <span class="text-indigo-600">de Pagos</span>
      </h2>
      <p class="text-xl text-gray-500 text-center font-bold">{{ meses }} Meses</p>
      <p class="text-xl text-gray-500 text-center font-bold">Total a Pagar: {{ formatearDinero(total) }}</p>
      <p class="text-xl text-gray-500 text-center font-bold">Mensuales: {{ formatearDinero(pagoMensual) }}</p>
    </div>
    <p v-else class="text-center">Añada una cantidad y un Plazo a Pagar</p>
  </div>
</template>
