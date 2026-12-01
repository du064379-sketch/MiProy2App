<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-button class="home-button" router-link="/home" aria-label="Volver a la página principal">
            <ion-icon slot="start" :icon="arrowBackOutline" />
            Inicio
          </ion-button>
        </ion-buttons>
        <ion-title>Estudiantes</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="students-content">
      <main class="students-page">
        <section class="page-intro">
          <div>
            <p class="eyebrow">COMUNIDAD ESCOLAR</p>
            <h1>Directorio de estudiantes</h1>
            <p class="intro-copy">Consulta y administra la información de tus estudiantes.</p>
          </div>
          <ion-button class="add-button" @click="openModal">
            <ion-icon slot="start" :icon="personAddOutline" />
            Agregar estudiante
          </ion-button>
        </section>

        <section class="directory" aria-labelledby="directory-title">
          <div class="directory-heading">
            <div>
              <h2 id="directory-title">Todos los estudiantes</h2>
              <p>{{ students.length }} {{ students.length === 1 ? 'estudiante' : 'estudiantes' }} registrados</p>
            </div>
            <ion-icon class="directory-icon" :icon="peopleOutline" aria-hidden="true" />
          </div>

          <div v-if="students.length" class="student-grid">
            <article v-for="student in students" :key="student.id" class="student-card">
              <div class="student-card-top">
                <div class="avatar" aria-hidden="true">{{ initials(student.name) }}</div>
                <span class="student-status"><span></span>Activo</span>
              </div>
              <h3>{{ student.name }}</h3>
              <div class="student-detail">
                <ion-icon :icon="schoolOutline" aria-hidden="true" />
                <span>{{ student.grade }}</span>
              </div>
              <div v-if="student.email" class="student-detail">
                <ion-icon :icon="mailOutline" aria-hidden="true" />
                <span>{{ student.email }}</span>
              </div>
            </article>
          </div>

          <div v-else class="empty-state">
            <ion-icon :icon="peopleOutline" aria-hidden="true" />
            <h3>Aún no hay estudiantes</h3>
            <p>Agrega el primer estudiante para comenzar tu directorio.</p>
          </div>
        </section>
      </main>

      <ion-modal
        :is-open="isModalOpen"
        class="student-modal"
        :breakpoints="[0, 0.72, 0.95]"
        :initial-breakpoint="0.72"
        @didDismiss="closeModal"
      >
        <ion-content class="modal-content">
          <div class="modal-panel">
            <div class="modal-heading">
              <div class="modal-icon"><ion-icon :icon="personAddOutline" /></div>
              <ion-button class="close-button" fill="clear" aria-label="Cerrar formulario" @click="closeModal">
                <ion-icon :icon="closeOutline" />
              </ion-button>
              <p class="eyebrow">NUEVO REGISTRO</p>
              <h2>Agregar estudiante</h2>
              <p>Completa los datos para añadirlo al directorio.</p>
            </div>

            <form class="student-form" @submit.prevent="addStudent">
              <ion-input
                v-model="studentName"
                label="Nombre completo"
                label-placement="stacked"
                placeholder="Ej. Andrea Martínez"
                autocomplete="name"
                required
              />
              <ion-input
                v-model="studentGrade"
                label="Grado o grupo"
                label-placement="stacked"
                placeholder="Ej. 3° A"
                required
              />
              <ion-input
                v-model="studentEmail"
                label="Correo electrónico (opcional)"
                label-placement="stacked"
                type="email"
                placeholder="estudiante@ejemplo.com"
                autocomplete="email"
              />
              <div class="form-actions">
                <ion-button class="cancel-button" fill="outline" type="button" @click="closeModal">
                  Cancelar
                </ion-button>
                <ion-button class="save-button" type="submit" :disabled="!canSave">
                  <ion-icon slot="start" :icon="checkmarkOutline" />
                  Guardar estudiante
                </ion-button>
              </div>
            </form>
          </div>
        </ion-content>
      </ion-modal>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import {
  IonButton,
  IonButtons,
  IonContent,
  IonHeader,
  IonIcon,
  IonInput,
  IonModal,
  IonPage,
  IonTitle,
  IonToolbar,
} from '@ionic/vue';
import {
  arrowBackOutline,
  checkmarkOutline,
  closeOutline,
  mailOutline,
  peopleOutline,
  personAddOutline,
  schoolOutline,
} from 'ionicons/icons';

interface Student {
  id: number;
  name: string;
  grade: string;
  email: string;
}

const students = ref<Student[]>([
  { id: 1, name: 'Sofía Ramírez', grade: '3° A', email: 'sofia.ramirez@ejemplo.com' },
  { id: 2, name: 'Mateo Hernández', grade: '2° B', email: 'mateo.hernandez@ejemplo.com' },
  { id: 3, name: 'Valentina Torres', grade: '4° A', email: 'valentina.torres@ejemplo.com' },
]);

const isModalOpen = ref(false);
const studentName = ref('');
const studentGrade = ref('');
const studentEmail = ref('');

const canSave = computed(() => {
  const email = studentEmail.value.trim();
  return (
    studentName.value.trim().length > 0 &&
    studentGrade.value.trim().length > 0 &&
    (!email || /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email))
  );
});

function initials(name: string) {
  return name
    .trim()
    .split(/\s+/)
    .slice(0, 2)
    .map((part) => part.charAt(0))
    .join('')
    .toLocaleUpperCase();
}

function openModal() {
  isModalOpen.value = true;
}

function closeModal() {
  isModalOpen.value = false;
  studentName.value = '';
  studentGrade.value = '';
  studentEmail.value = '';
}

function addStudent() {
  if (!canSave.value) return;

  students.value.unshift({
    id: Date.now(),
    name: studentName.value.trim(),
    grade: studentGrade.value.trim(),
    email: studentEmail.value.trim(),
  });
  closeModal();
}
</script>

<style scoped>
.students-content {
  --background: #f1f5fb;
  --background: linear-gradient(145deg, #f1f5fb 0%, #f5f8fc 55%, #eef7f7 100%);
}

.students-page {
  width: min(1120px, 100%);
  margin: 0 auto;
  padding: 38px 28px 56px;
}

.page-intro,
.directory-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.page-intro {
  position: relative;
  overflow: hidden;
  min-height: 190px;
  padding: 32px 36px;
  border: 1px solid rgb(255 255 255 / 55%);
  border-radius: 24px;
  background: linear-gradient(118deg, #3046a8 0%, #536bd5 58%, #35a6a0 130%);
  box-shadow: 0 18px 38px rgb(52 75 168 / 20%);
}

.page-intro::after {
  position: absolute;
  top: -110px;
  right: 12%;
  width: 270px;
  height: 270px;
  border: 1px solid rgb(255 255 255 / 14%);
  border-radius: 50%;
  background: rgb(255 255 255 / 5%);
  content: '';
  pointer-events: none;
}

.page-intro::before {
  position: absolute;
  right: -40px;
  bottom: -180px;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: rgb(122 231 204 / 14%);
  content: '';
  pointer-events: none;
}

.page-intro > div,
.page-intro .add-button {
  position: relative;
  z-index: 1;
}

.eyebrow {
  margin: 0 0 9px;
  color: #6474d9;
  font-size: 0.72rem;
  font-weight: 750;
  letter-spacing: 0.12em;
}

.page-intro .eyebrow {
  color: #b7f3e5;
}

.page-intro h1 {
  margin: 0;
  color: #fff;
  font-size: clamp(1.7rem, 3vw, 2.2rem);
  font-weight: 750;
  letter-spacing: -0.035em;
}

.intro-copy {
  margin: 9px 0 0;
  color: rgb(255 255 255 / 82%);
  font-size: 0.96rem;
}

.directory-heading p {
  margin: 8px 0 0;
  color: #7b8498;
  font-size: 0.94rem;
}

.add-button,
.save-button {
  --background: #f7c96a;
  --background-hover: #f2bb4d;
  --border-radius: 12px;
  --box-shadow: 0 7px 18px rgb(22 37 94 / 20%);
  --color: #28356f;
  font-weight: 650;
  text-transform: none;
}

.add-button {
  min-height: 48px;
  flex-shrink: 0;
}

.directory {
  margin-top: 36px;
  padding: 26px;
  border: 1px solid #e2e8f2;
  border-radius: 20px;
  background: rgb(255 255 255 / 94%);
  box-shadow: 0 12px 32px rgb(31 47 91 / 7%);
}

.directory-heading {
  padding-bottom: 22px;
  border-bottom: 1px solid #edf0f5;
}

.directory-heading h2 {
  margin: 0;
  color: #26314f;
  font-size: 1.12rem;
  font-weight: 700;
}

.directory-heading p {
  margin-top: 5px;
  font-size: 0.86rem;
}

.directory-icon {
  color: #4c9f9e;
  font-size: 1.6rem;
}

.student-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 235px), 1fr));
  gap: 16px;
  padding-top: 22px;
}

.student-card {
  --card-accent: #536bd5;
  --card-soft: #edf0ff;
  min-width: 0;
  padding: 20px;
  border: 1px solid #edf0f6;
  border-top: 3px solid var(--card-accent);
  border-radius: 16px;
  background: linear-gradient(145deg, #fff 35%, var(--card-soft));
  transition:
    transform 160ms ease,
    box-shadow 160ms ease,
    border-color 160ms ease;
}

.student-card:nth-child(4n + 2) {
  --card-accent: #249b91;
  --card-soft: #eaf8f5;
}

.student-card:nth-child(4n + 3) {
  --card-accent: #e28a50;
  --card-soft: #fff4eb;
}

.student-card:nth-child(4n + 4) {
  --card-accent: #9266c8;
  --card-soft: #f5effb;
}

.student-card:hover {
  transform: translateY(-3px);
  border-color: var(--card-accent);
  box-shadow: 0 12px 24px rgb(31 47 91 / 8%);
}

.student-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 17px;
}

.avatar,
.modal-icon {
  display: grid;
  place-items: center;
  color: var(--card-accent, #5867d5);
  background: var(--card-soft, #edf0ff);
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 15px;
  font-size: 0.95rem;
  font-weight: 750;
}

.student-status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 9px;
  border-radius: 999px;
  color: #398665;
  background: #eff9f4;
  font-size: 0.72rem;
  font-weight: 650;
}

.student-status span {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #4ab384;
}

.student-card h3 {
  overflow: hidden;
  margin: 0 0 15px;
  color: #26314f;
  font-size: 1rem;
  font-weight: 700;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.student-detail {
  display: flex;
  align-items: center;
  gap: 9px;
  min-width: 0;
  margin-top: 10px;
  color: #7b8498;
  font-size: 0.83rem;
}

.student-detail ion-icon {
  flex: 0 0 auto;
  color: var(--card-accent);
  font-size: 1rem;
}

.student-detail span {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.empty-state {
  display: grid;
  justify-items: center;
  padding: 48px 16px 30px;
  color: #7b8498;
  text-align: center;
}

.empty-state > ion-icon {
  color: #4c9f9e;
  font-size: 2.5rem;
}

.empty-state h3 {
  margin: 14px 0 0;
  color: #26314f;
  font-size: 1rem;
}

.empty-state p {
  margin: 8px 0 0;
  font-size: 0.88rem;
}

.home-button {
  --background: rgba(var(--ion-color-primary-rgb), 0.1);
  --border-radius: 18px;
  --color: var(--ion-color-primary);
  --padding-start: 12px;
  --padding-end: 14px;
  font-weight: 600;
}

.home-button ion-icon {
  margin-inline-end: 6px;
}

.modal-content {
  --background: #f5f7ff;
}

.modal-panel {
  max-width: 560px;
  margin: 0 auto;
  padding: 30px 28px 28px;
  border-radius: 22px;
  background: #fff;
  box-shadow: 0 16px 42px rgb(39 58 128 / 12%);
}

.modal-heading {
  position: relative;
  padding-right: 42px;
}

.modal-icon {
  width: 46px;
  height: 46px;
  margin-bottom: 20px;
  border-radius: 14px;
  color: #fff;
  background: linear-gradient(140deg, #536bd5, #35a6a0);
  font-size: 1.35rem;
}

.close-button {
  position: absolute;
  top: -8px;
  right: -12px;
  --color: #7b8498;
  font-size: 1.2rem;
}

.modal-heading h2 {
  margin: 0;
  color: #1d2845;
  font-size: 1.55rem;
  font-weight: 750;
  letter-spacing: -0.03em;
}

.modal-heading > p:last-child {
  margin: 8px 0 0;
  color: #7b8498;
  font-size: 0.9rem;
}

.student-form {
  display: grid;
  gap: 18px;
  margin-top: 28px;
}

.student-form ion-input {
  --background: #f6f8fd;
  --border-color: #e4e8f0;
  --border-radius: 11px;
  --color: #26314f;
  --highlight-color-focused: #536bd5;
  --padding-bottom: 12px;
  --padding-end: 14px;
  --padding-start: 14px;
  --padding-top: 12px;
  border: 1px solid #e4e8f0;
  border-radius: 11px;
  font-size: 0.92rem;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 8px;
}

.cancel-button {
  --border-color: #dce1eb;
  --border-radius: 11px;
  --color: #626d83;
  font-weight: 600;
  text-transform: none;
}

.save-button {
  --border-radius: 11px;
  --box-shadow: none;
}

.save-button[disabled] {
  --background: #f8e6b9;
  --color: #77704e;
}

@media (max-width: 640px) {
  .students-page {
    padding: 28px 16px 40px;
  }

  .page-intro {
    align-items: flex-start;
    flex-direction: column;
    gap: 18px;
    padding: 26px 22px;
  }

  .add-button {
    width: 100%;
    margin: 0;
  }

  .directory {
    margin-top: 24px;
    padding: 20px 16px;
  }

  .student-grid {
    grid-template-columns: 1fr;
  }

  .modal-panel {
    padding: 26px 20px;
  }
}
</style>
