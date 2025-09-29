<template>
  <div class="app">
    <h1>Cadastro de Produtos</h1>
    
    <form @submit.prevent="adicionarProduto" class="form-produto">
      <div class="campo">
        <label for="nome">Nome do produto:</label>
        <input 
          type="text" 
          id="nome" 
          v-model="nome" 
          placeholder="Digite o nome do produto"
          required
        />
      </div>

      <div class="campo">
        <label for="preco">Preço:</label>
        <input 
          type="number" 
          id="preco" 
          v-model="preco" 
          placeholder="Digite o preço" 
          step="0.01"
          required
        />
      </div>

      <button type="submit">Adicionar produto</button>
    </form>

    <div v-if="mensagem" class="mensagem">
      {{ mensagem }}
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const nome = ref("")
const preco = ref("")
const mensagem = ref("")

async function adicionarProduto() {
  try {
    const produto = {
      nome: nome.value,
      preco: parseFloat(preco.value),
    }

    const resposta = await fetch("http://localhost:3000/produtos", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(produto),
    })

    if (!resposta.ok) {
      throw new Error("Erro ao cadastrar produto")
    }

    mensagem.value = "Produto adicionado com sucesso!"
    nome.value = ""
    preco.value = ""
  } catch (erro) {
    mensagem.value = "Erro: " + erro.message
  }
}
</script>

<style scoped>
.app {
  max-width: 400px;
  margin: 2rem auto;
  font-family: Arial, sans-serif;
}

.form-produto {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.campo {
  display: flex;
  flex-direction: column;
}

input {
  padding: 0.5rem;
  font-size: 1rem;
}

button {
  padding: 0.7rem;
  background: #42b983;
  color: white;
  border: none;
  font-size: 1rem;
  cursor: pointer;
}

button:hover {
  background: #369b6e;
}

.mensagem {
  margin-top: 1rem;
  padding: 0.5rem;
  background: #f0f0f0;
  border-left: 4px solid #42b983;
}
</style>
