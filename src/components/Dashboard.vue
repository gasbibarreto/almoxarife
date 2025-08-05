<script>
import Sidebar from "./Sidebar.vue";

export default {
  name: 'Dashboard',
  components: {
    Sidebar
  }
}
</script>
<template>
    <div class="container">
        <Sidebar></Sidebar>
        <main class="main-content">
      <h2>Dashboard</h2>
      <div class="dashboard-cards">
        <div class="card">
          <p>Total de Materiais</p>
          <h3>120</h3>
        </div>
        <div class="card">
          <p>Entradas no mês</p>
          <h3>30</h3>
        </div>
      </div>

      <h3 style="margin-top:2rem;">Últimos Registros</h3>
      <table class="table">
        <thead>
          <tr>
            <th>Data</th>
            <th>Material</th>
            <th>Tipo</th>
            <th>Quantidade</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>01/08/2025</td>
            <td>Papel A4</td>
            <td>Entrada</td>
            <td>500</td>
          </tr>
        </tbody>
      </table>
    </main>
  </div>
</template>

<style scoped>
.container {
    display: flex;
    min-height: 100vh;
}

.main-content {
    flex: 1;
    padding: 2rem;
    background-color: #f5f7fa;
}

.dashboard-cards {
    display: flex;
    gap: 1.5rem;
}

.card {
    background: white;
    padding: 1.5rem;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.card h3 {
    font-size: 2rem;
    color: #1e88e5;
    margin-top: 0.5rem;
}

.table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.table th,
.table td {
    padding: 1rem;
    text-align: left;
    border-bottom: 1px solid #eee;
}

.table th {
    background-color: #f8f9fa;
    font-weight: 600;
}
</style>