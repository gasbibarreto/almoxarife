<script>

</script>
<template>
    <div class="container">
        <form>
            <label for="email">E-mail</label>
            <input type="email" id="email" required />

            <label for="senha">Senha</label>
            <input type="password" id="senha" required />

            <button type="submit">Entrar</button>
        </form>
    </div>
</template>

<style scoped>
.container {
    display: flex;
    justify-content: center;
    height: 100vh;
    background-color: #f5f7fa;
    align-items: center;
}

form {
  background-color: #ffffff;
  padding: 2rem;
  border-radius: 10px;
  width: 100%;
  max-width: 350px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

/* Título */
form h2 {
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  text-align: center;
  color: #1e88e5;
}

/* Labels */
form label {
  display: block;
  margin-bottom: 0.25rem;
  font-weight: 500;
  color: #333;
}

/* Campos de input */
form input {
  width: 100%;
  padding: 10px;
  margin-bottom: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
  transition: border 0.2s;
}

form input:focus {
  border-color: #1e88e5;
  outline: none;
}

/* Botão */
form button {
  width: 100%;
  padding: 10px;
  background-color: #1e88e5;
  color: #fff;
  font-weight: bold;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

form button:hover {
  background-color: #1565c0;
}

/* Responsivo */
@media (max-width: 480px) {
  form {
    padding: 1.5rem;
  }
}

</style>