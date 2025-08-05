<template>
    <aside class="sidebar">
        <a href="#">Dashboard</a>
        <a href="materiais.html">Materiais</a>
        <a href="movimentacoes.html">Movimentações</a>
        <a href="usuarios.html">Usuários</a>
        <a href="#">Sair</a>
    </aside>
</template>

<script>
export default {
  name: 'Sidebar'
}
</script>

<style>
/* Sidebar */
.sidebar {
    width: 220px;
    background-color: #1e88e5;
    color: #fff;
    padding: 1.5rem 1rem;
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
    position: sticky;
    top: 0;
    height: 100vh;
}

.sidebar a {
    color: #ffff;
    text-decoration: none;
    font-weight: 500;
    padding: 0.5rem;
    border-radius: 6px;
}

.sidebar a:hover {
    background-color: rgba(255, 255, 255, 0.1);
}
</style>