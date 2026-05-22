<template>
  <div>
    <h2>Administrator Dashboard</h2>
    <table v-if="applications.length > 0">
      <thead>
        <tr>
          <th>Firstname</th>
          <th>Surname</th>
          <th>DOB</th>
          <th>Address</th>
          <th>Phone</th>
          <th>Gender</th>
          <th>National ID</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(app, index) in applications" :key="index">
          <td>{{ app.firstname }}</td>
          <td>{{ app.surname }}</td>
          <td>{{ app.dob }}</td>
          <td>{{ app.address }}</td>
          <td>{{ app.phone }}</td>
          <td>{{ app.gender }}</td>
          <td>{{ app.nationalId }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else>No applicants yet.</p>
  </div>
</template>

<script setup>
defineProps({
  applications: Array
})
</script>

<style>
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}
th, td {
  border: 1px solid #ddd;
  padding: 8px;
}
</style>
