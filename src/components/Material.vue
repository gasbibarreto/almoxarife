<script>
import Sidebar from "./Sidebar.vue";
export default {
  components: { Sidebar }
}
</script>
<template>
  <div class="container">
    <Sidebar />
    <main class="materials-container">

      <form class="materials-form">
      <h2 class="section-title">Cadastro de Materiais</h2>

        <label for="nome">Nome do Material</label>
        <input type="text" id="nome" />

        <label for="quantidade">Quantidade</label>
        <input type="number" id="quantidade" />

        <label for="localizacao">Localização</label>
        <input type="text" id="localizacao" />

        <label for="descricao">Descrição</label>
        <textarea id="descricao"></textarea>

        <button type="submit">Salvar</button>
      </form>

      <div class="material-list">
        <h3 class="section-title">Lista de Materiais</h3>
        <table class="materials-table">
          <thead>
            <tr>
              <th>Nome</th>
              <th>Quantidade</th>
              <th>Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Caneta Azul</td>
              <td>150</td>
              <td><button>Editar</button> <button>Excluir</button></td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  </div>

</template>
<style scoped>
/* === CSS para materials.html === */
.container {
  display: flex;
  min-height: 100vh;
  width: 100%; /* Adicionado para garantir largura total */
}

.materials-container {
  display: flex;
  width: 100%;
  margin: 0 auto;
  min-height: 80vh; /* Opcional: faz o container crescer na vertical */
  padding: 2rem;
  gap: 2rem;
  align-items: flex-start; /* Garante alinhamento no topo */
}

.materials-form {
  flex: 0 0 350px; /* largura fixa ou mínima para o formulário */
  max-width: 400px;
  background-color: #fff;
  padding: 2rem; /* Aumentado para mais conforto */
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.materials-form label {
  display: block;
  margin-bottom: 0.25rem;
  font-weight: 500;
}

.materials-form input,
.materials-form textarea,
.materials-form select {
  width: 100%;
  padding: 0.5rem;
  margin-bottom: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.materials-form button {
  padding: 0.6rem 1.2rem;
  background-color: #1e88e5;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.materials-form button:hover {
  background-color: #1565c0;
}

.material-list {
  flex: 1 1 0%; /* ocupa todo o espaço restante */
  min-width: 0; /* importante para evitar overflow em flexbox */
  overflow-x: auto; /* Para tabela responsiva */
}

.section-title {
  margin-bottom: 1rem;
  font-size: 1.5rem;
  color: #1e88e5;
}

.materials-table {
  width: 100%;
  max-width: 1200px;
  border-collapse: collapse;
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  border-radius: 8px;
  overflow: hidden;
}

.materials-table th,
.materials-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #eee;
  text-align: left;
}

.materials-table th {
  background-color: #f0f0f0;
  font-weight: 600;
  color: #333;
}

/* === CSS para movimentacoes.html === */

.mov-container {
  padding: 2rem;
}

.mov-container h2 {
  font-size: 1.5rem;
  color: #1e88e5;
  margin-bottom: 1rem;
}

.mov-table {
  width: 100%;
  background-color: #fff;
  border-collapse: collapse;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.mov-table th,
.mov-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #ddd;
  text-align: left;
}

.mov-table th {
  background-color: #f0f0f0;
  font-weight: 600;
  color: #333;
}

.mov-table tr:last-child td {
  border-bottom: none;
}

.mov-filters {
  margin-bottom: 1.5rem;
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.mov-filters select,
.mov-filters input {
  padding: 0.5rem;
  border-radius: 6px;
  border: 1px solid #ccc;
}

@media (max-width: 900px) {
  .materials-container {
    flex-direction: column;
    padding: 1rem;
  }
  .materials-form, .material-list {
    max-width: 100%;
  }
}

@media (max-width: 768px) {

  .materials-form,
  .mov-filters {
    flex-direction: column;
  }

  .mov-filters {
    gap: 0.5rem;
  }
}
</style>