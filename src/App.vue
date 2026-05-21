<script setup>
import { ref, reactive } from 'vue'

// Tab control
const currentTab = ref('form')

// Form data object
const form = reactive({
  firstname: '',
  surname: '',
  dob: '',
  address: '',
  phone: '',
  gender: '',
  nationalId: ''
})

// Applicants list & UI state
const applicants = ref([])
const submitted = ref(false)

function submitApplication() {
  // Save a copy of the form data
  applicants.value.push({ ...form })

  // Clear the form
  Object.assign(form, {
    firstname: '', surname: '', dob: '',
    address: '', phone: '', gender: '', nationalId: ''
  })

  // Show success message
  submitted.value = true
  setTimeout(() => submitted.value = false, 3000)
}
</script>

<template>
  <div class="app">
    <header>
      <h1>🏢 Job Agency Portal</h1>
      <nav class="tabs">
        <button
          :class="{ active: currentTab === 'form' }"
          @click="currentTab = 'form'"
        >
          📝 Applicant Form
        </button>
        <button
          :class="{ active: currentTab === 'admin' }"
          @click="currentTab = 'admin'"
        >
          🗂 Administrator Dashboard
          <span v-if="applicants.length" class="badge">{{ applicants.length }}</span>
        </button>
      </nav>
    </header>

    <!-- APPLICANT FORM TAB -->
    <main v-if="currentTab === 'form'" class="tab-content">
      <h2>Applicant Form</h2>

      <div v-if="submitted" class="success-msg">
        ✅ Application submitted successfully!
      </div>

      <form @submit.prevent="submitApplication">

        <div class="row">
          <div class="form-group">
            <label for="firstname">First Name</label>
            <input id="firstname" v-model="form.firstname" type="text"
              placeholder="e.g. John" required />
          </div>
          <div class="form-group">
            <label for="surname">Surname</label>
            <input id="surname" v-model="form.surname" type="text"
              placeholder="e.g. Doe" required />
          </div>
        </div>

        <div class="form-group">
          <label for="dob">Date of Birth</label>
          <input id="dob" v-model="form.dob" type="date" required />
        </div>

        <div class="form-group">
          <label for="address">Address</label>
          <textarea id="address" v-model="form.address"
            placeholder="Enter full address..." rows="3" required></textarea>
        </div>

        <div class="form-group">
          <label for="phone">Phone Number</label>
          <input id="phone" v-model="form.phone" type="tel"
            placeholder="e.g. +250 788 000 000" required />
        </div>

        <div class="form-group">
          <label>Gender</label>
          <div class="radio-group">
            <label><input type="radio" v-model="form.gender" value="Male" required /> Male</label>
            <label><input type="radio" v-model="form.gender" value="Female" /> Female</label>
            <label><input type="radio" v-model="form.gender" value="Other" /> Other</label>
          </div>
        </div>

        <div class="form-group">
          <label for="nationalId">National ID</label>
          <input id="nationalId" v-model="form.nationalId" type="text"
            placeholder="e.g. 1199980012345678" required />
        </div>

        <button type="submit" class="btn-submit">Submit Application</button>
      </form>
    </main>

    <!-- ADMIN DASHBOARD TAB -->
    <main v-if="currentTab === 'admin'" class="tab-content">
      <h2>Administrator Dashboard</h2>

      <p v-if="applicants.length === 0" class="empty-msg">
        📭 No applicants yet. Applications will appear here once submitted.
      </p>

      <div v-else class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>Full Name</th>
              <th>Date of Birth</th>
              <th>Gender</th>
              <th>Phone</th>
              <th>National ID</th>
              <th>Address</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(applicant, index) in applicants" :key="index">
              <td>{{ index + 1 }}</td>
              <td>{{ applicant.firstname }} {{ applicant.surname }}</td>
              <td>{{ applicant.dob }}</td>
              <td>{{ applicant.gender }}</td>
              <td>{{ applicant.phone }}</td>
              <td>{{ applicant.nationalId }}</td>
              <td>{{ applicant.address }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  </div>
</template>

<style scoped>
* { box-sizing: border-box; }

.app {
  font-family: 'Segoe UI', sans-serif;
  max-width: 850px;
  margin: 30px auto;
  padding: 0 20px;
  color: #222;
}

header { margin-bottom: 30px; }
h1 { font-size: 1.8rem; margin-bottom: 15px; color: #1a1a2e; }
h2 { margin-top: 0; color: #1a1a2e; }

/* Tabs */
.tabs { display: flex; gap: 10px; }
.tabs button {
  padding: 10px 20px;
  border: 2px solid #ddd;
  border-radius: 8px 8px 0 0;
  background: #f5f5f5;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.2s;
  position: relative;
}
.tabs button.active {
  background: #42b883;
  color: white;
  border-color: #42b883;
}
.badge {
  background: white;
  color: #42b883;
  border-radius: 50%;
  padding: 1px 6px;
  font-size: 0.75rem;
  margin-left: 6px;
  font-weight: bold;
}

/* Tab Content */
.tab-content {
  border: 2px solid #42b883;
  border-radius: 0 8px 8px 8px;
  padding: 30px;
  background: white;
  box-shadow: 0 4px 12px rgba(0,0,0,0.07);
}

/* Form */
.row { display: flex; gap: 15px; }
.row .form-group { flex: 1; }

.form-group {
  margin-bottom: 18px;
  display: flex;
  flex-direction: column;
}
label { font-weight: 600; margin-bottom: 6px; font-size: 0.9rem; color: #444; }

input[type="text"],
input[type="date"],
input[type="tel"],
textarea {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.2s;
  font-family: inherit;
}
input:focus, textarea:focus {
  outline: none;
  border-color: #42b883;
  box-shadow: 0 0 0 3px rgba(66,184,131,0.15);
}

.radio-group { display: flex; gap: 20px; margin-top: 4px; }
.radio-group label { font-weight: normal; flex-direction: row; align-items: center; gap: 6px; }
.radio-group input { width: auto; margin: 0; }

.btn-submit {
  width: 100%;
  padding: 12px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  margin-top: 8px;
  transition: background 0.2s;
}
.btn-submit:hover { background: #35495e; }

/* Success message */
.success-msg {
  background: #e8f8f0;
  border: 1px solid #42b883;
  color: #2d7a57;
  padding: 12px 16px;
  border-radius: 6px;
  margin-bottom: 20px;
  font-weight: 600;
}

/* Empty state */
.empty-msg {
  text-align: center;
  color: #888;
  font-size: 1.1rem;
  padding: 40px 0;
}

/* Table */
.table-wrapper { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
th {
  background: #1a1a2e;
  color: white;
  padding: 12px 14px;
  text-align: left;
  white-space: nowrap;
}
td { padding: 11px 14px; border-bottom: 1px solid #eee; }
tr:hover td { background: #f0faf5; }
tr:last-child td { border-bottom: none; }
</style>