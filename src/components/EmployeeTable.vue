<template>
<div class="card border-0 shadow-sm">
<div class="card-header bg-white border-0">
<div class="d-flex justify-content-between align-items-center mb-3">
<h6 class="fw-bold mb-0">All Employees</h6>
<button class="btn btn-primary btn-sm">
<i class="bi bi-download me-1"></i>
Export
</button>
</div>

  <div class="d-flex align-items-center gap-3">
    <div class="position-relative">
      <input
        type="text"
        class="form-control form-control-sm"
        placeholder="Search Employee"
        style="padding-left: 35px; width: 250px;"
        v-model="searchQuery"
      >
      <i class="bi bi-search position-absolute top-50 start-0 translate-middle-y ms-2 text-muted"></i>
    </div>

    <select class="form-select form-select-sm" style="width: auto;" v-model="statusFilter">
      <option value="">All Status</option>
      <option value="full-time">Full-time</option>
      <option value="freelance">Freelance</option>
    </select>

    <select class="form-select form-select-sm" style="width: auto;" v-model="roleFilter">
      <option value="">All Role</option>
      <option value="designer">Designer</option>
      <option value="developer">Developer</option>
    </select>
  </div>
</div>

<div class="card-body p-0">
  <div class="table-responsive">
    <table class="table table-hover mb-0">
      <thead class="border-0">
        <tr>
          <th class="px-4">
            <input type="checkbox" class="form-check-input">
          </th>
          <th>Employee ID</th>
          <th>Employee name</th>
          <th>Email</th>
          <th>Role</th>
          <th>Departments</th>
          <th>Status</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="employee in filteredEmployees" :key="employee.id">
          <td class="px-4">
            <input type="checkbox" class="form-check-input">
          </td>
          <td>
            <span class="fw-medium">{{ employee.id }}</span>
          </td>
          <td>
            <div class="d-flex align-items-center">
              <img :src="employee.avatar" :alt="employee.name" class="avatar me-2">
              <span class="fw-medium">{{ employee.name }}</span>
            </div>
          </td>
          <td>
            <span class="text-muted">{{ employee.email }}</span>
          </td>
          <td>
            <span class="text-muted">{{ employee.role }}</span>
          </td>
          <td>
            <span class="text-muted">{{ employee.department }}</span>
          </td>
          <td>
            <span
              class="status-badge"
              :class="{
                'status-fulltime': employee.status === 'full-time',
                'status-freelance': employee.status === 'freelance'
              }"
            >
              {{ employee.status === 'full-time' ? 'Full-time' : 'Freelance' }}
            </span>
          </td>
          <td>
            <div class="d-flex align-items-center gap-2">
              <button class="btn btn-sm btn-outline-primary">
                <i class="bi bi-eye"></i>
              </button>
              <button class="btn btn-sm btn-outline-light text-muted border-0">
                <i class="bi bi-three-dots"></i>
              </button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</div>
</template>

<script>
import { ref, computed } from 'vue';

export default {
name: 'EmployeeTable',
setup() {
const searchQuery = ref('');
const statusFilter = ref('');
const roleFilter = ref('');

const employees = ref([
  {
    id: 'TUR671219',
    name: 'Ahsan Tapadar',
    email: 'ahsan.tur@mail.com',
    role: 'Sr UI/UX Designer',
    department: 'Team Projects',
    status: 'full-time',
    avatar: 'https://randomuser.me/api/portraits/men/1.jpg'
  },
  {
    id: 'TUR185103',
    name: 'Washi Bin M.',
    email: 'washi.tur@mail.com',
    role: 'Lead Product Designer',
    department: 'Head of Projects',
    status: 'full-time',
    avatar: 'https://randomuser.me/api/portraits/men/2.jpg'
  },
  {
    id: 'TUR715481',
    name: 'Koyes Ahmed',
    email: 'koyes.tur@mail.com',
    role: 'Sr UX Designer',
    department: 'Client & Team Work',
    status: 'full-time',
    avatar: 'https://randomuser.me/api/portraits/men/3.jpg'
  },
  {
    id: 'TUR016481',
    name: 'Turja Sen Das',
    email: 'Turja.tur@mail.com',
    role: 'Mid UI Designer',
    department: 'Case Study',
    status: 'freelance',
    avatar: 'https://randomuser.me/api/portraits/women/4.jpg'
  }
]);

const filteredEmployees = computed(() => {
  let filtered = employees.value;

  if (searchQuery.value) {
    filtered = filtered.filter(employee =>
      employee.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      employee.email.toLowerCase().includes(searchQuery.value.toLowerCase())
    );
  }

  if (statusFilter.value) {
    filtered = filtered.filter(employee => employee.status === statusFilter.value);
  }

  if (roleFilter.value) {
    filtered = filtered.filter(employee =>
      employee.role.toLowerCase().includes(roleFilter.value.toLowerCase())
    );
  }

  return filtered;
});

return {
  searchQuery,
  statusFilter,
  roleFilter,
  filteredEmployees
};
}
}
</script>

<style scoped>
.card {
transition: all 0.3s ease;
}

.table th {
border-top: none;
font-weight: 600;
color: #6c757d;
font-size: 0.875rem;
padding: 1rem 0.75rem;
background-color: #f8f9fa;
}

.table td {
padding: 1rem 0.75rem;
vertical-align: middle;
border-top: 1px solid #f0f0f0;
}

.table tbody tr:hover {
background-color: #f8f9fa;
}

.avatar {
width: 32px;
height: 32px;
border-radius: 50%;
object-fit: cover;
}

.status-badge {
padding: 0.25rem 0.75rem;
border-radius: 20px;
font-size: 0.75rem;
font-weight: 500;
}

.status-fulltime {
background-color: #d1e7dd;
color: #0f5132;
}

.status-freelance {
background-color: #fff3cd;
color: #664d03;
}

.form-control:focus,
.form-select:focus {
border-color: #6c5ce7;
box-shadow: 0 0 0 0.2rem rgba(108, 92, 231, 0.25);
}

.pie-chart-container {
width: 100%;
height: 250px;
}
</style>
