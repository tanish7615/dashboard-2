<template>
  <div class="card h-100 border-0 shadow-sm">
    <div class="card-header bg-white border-0 d-flex justify-content-between align-items-center">
      <h6 class="fw-bold mb-0">Total Employees</h6>
      <button class="btn btn-sm btn-outline-light text-muted border-0">
        <i class="bi bi-three-dots"></i>
      </button>
    </div>
    <div class="card-body">
      <!-- Full-time Employee box -->
      <div class="employee-stat fulltime-stat mb-3">
        <div class="d-flex justify-content-between align-items-center">
          <div class="d-flex align-items-baseline">
            <h2 class="fw-bold mb-0 me-2">{{ fullTimeEmployees.count }}</h2>
            <span class="badge text-success">
              <i class="bi bi-arrow-up"></i> {{ fullTimeEmployees.change }}
            </span>
          </div>
          <small class="text-muted">Fulltime Employee</small>
        </div>
      </div>
      
      <!-- Freelance Employee box -->
      <div class="employee-stat freelance-stat">
        <div class="d-flex justify-content-between align-items-center">
          <div class="d-flex align-items-baseline">
            <h2 class="fw-bold mb-0 me-2">{{ freelanceEmployees.count }}</h2>
            <span class="badge text-warning">
              <i class="bi bi-arrow-up"></i> {{ freelanceEmployees.change }}
            </span>
          </div>
          <small class="text-muted">Freelance Employee</small>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'TotalEmployees',
  setup() {
    // Reactive data for employee counts
    const fullTimeEmployees = ref({ count: 150, change: '50' });
    const freelanceEmployees = ref({ count: 50, change: '10' });

    return {
      fullTimeEmployees,
      freelanceEmployees,
    };
  }
}
</script>

<style scoped>
.card {
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.1) !important;
}

.employee-stat {
  padding: 1rem;
  border-radius: 8px;
}

.fulltime-stat {
  background-color: #d1e7dd;
}

.freelance-stat {
  background-color: #fff3cd;
}

.text-success {
  color: #198754 !important;
  font-weight: 500;
}

.text-warning {
  color: #664d03 !important;
  font-weight: 500;
}

.badge {
  background-color: transparent !important;
  padding: 0;
  font-weight: 500;
}

small.text-muted {
  font-size: 0.875rem;
  font-weight: 500;
}
</style>
