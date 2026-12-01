<template>
 <div class="menu-card"
    :style="{borderTop:`5px solid ${item.color}`}">
    <ion-icon
     :icon="item.icono"
     :style="{color: item.color}"/>
    <span :style="{color: item.color}">
        {{ item.nombre}}</span>
  
 </div>
</template>
<script setup lang="ts">
import { IonIcon } from '@ionic/vue';
import { defineProps } from 'vue';

const props = defineProps({
  item: {
    type: Object,
      required: true
    }
  }
);
</script>
<style scoped>
.menu-card {
    aspect-ratio:1;
    background-color: #f0f0f0;
    border-radius:16px;
    box-shadow:0 2px 4px rgba(0,0,0,0.12);

    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    align-items:center;

    cursor:pointer;
    transition: transform 0.2s, box-shadow 0.2s;

}
.menu-card:hover {
    transform: scale(1.05);
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}
.menu-card ion-icon {
    text-align:center;
    font-size: 2em;
    margin-bottom: 8px;
    font-weight: 2em;
    background-color: #d68d8d;
    border-radius: 50%;
    padding: 10px;

}
.menu-card span {
    font-size: 1.2em;
    font-weight: bold;
}


</style>