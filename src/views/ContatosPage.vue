<template>
    <ion-page>
        <ion-header>
            <ion-toolbar>
                <ion-buttons slot="start">
                    <ion-button color="primary" router-link="/">Voltar</ion-button>
                </ion-buttons>
            </ion-toolbar>
        </ion-header>
  <ion-content>
    <ion-title>Contatos</ion-title>
    <ion-button @click="incrementar()">Contador</ion-button>
 
    <ion-title> {{ valor }}</ion-title>
  </ion-content>
  </ion-page>
   
</template>
 
<script setup lang="ts">
import { IonButton, IonContent, IonTitle, IonPage, IonHeader, IonToolbar, IonButtons } from '@ionic/vue';
import { ref } from 'vue';    
const valor = ref(0);
const incrementar = () => {
  valor.value = valor.value + 1;
};
</script>