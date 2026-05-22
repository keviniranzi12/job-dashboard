<template>
  <div id="app">
    <h1>Job Application Dashboard</h1>

    <!-- Tab Navigation -->
    <div class="tabs">
      <button :class="{ active: currentTab === 'form' }" @click="currentTab = 'form'">Applicant Form</button>
      <button :class="{ active: currentTab === 'dashboard' }" @click="currentTab = 'dashboard'">Administrator Dashboard</button>
    </div>

    <!-- Conditional Rendering -->
    <ApplicantForm 
      v-if="currentTab === 'form'" 
      @submitted="addApplication" 
    />

    <AdminDashboard 
      v-if="currentTab === 'dashboard'" 
      :applications="applications" 
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ApplicantForm from './ApplicantForm.vue'
import AdminDashboard from './AdminDashboard.vue'

const currentTab = ref('form')
const applications = ref([])

function addApplication(applicant) {
  applications.value.push(applicant)
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 20px;
}
.tabs button {
  margin: 10px;
  padding: 10px 20px;
  cursor: pointer;
}
</style>
