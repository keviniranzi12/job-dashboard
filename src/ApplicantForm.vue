<template>
  <form @submit.prevent="submitForm">
    <label>Firstname:</label>
    <input type="text" v-model="form.firstname" required />

    <label>Surname:</label>
    <input type="text" v-model="form.surname" required />

    <label>Date of Birth:</label>
    <input type="date" v-model="form.dob" required />

    <label>Address:</label>
    <textarea v-model="form.address"></textarea>

    <label>Phone Number:</label>
    <input type="tel" v-model="form.phone" required />

    <label>Gender:</label>
    <input type="radio" value="Male" v-model="form.gender" /> Male
    <input type="radio" value="Female" v-model="form.gender" /> Female
    <input type="radio" value="Other" v-model="form.gender" /> Other

    <label>National ID:</label>
    <input type="text" v-model="form.nationalId" required />

    <button type="submit">Submit Application</button>

    <p v-if="successMessage" class="success">{{ successMessage }}</p>
  </form>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['submitted'])

const form = ref({
  firstname: '',
  surname: '',
  dob: '',
  address: '',
  phone: '',
  gender: '',
  nationalId: ''
})

const successMessage = ref('')

function submitForm() {
  // Emit applicant data to parent
  emit('submitted', { ...form.value })
  successMessage.value = "Application submitted successfully!"
  
  // Reset form
  form.value = {
    firstname: '',
    surname: '',
    dob: '',
    address: '',
    phone: '',
    gender: '',
    nationalId: ''
  }
}
</script>

<style>
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 400px;
  margin: auto;
}
.success {
  color: green;
  font-weight: bold;
}
</style>
