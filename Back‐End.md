# Back-End (Services e localStorage)

Segue um guia de como usar as classes e APIs para buscar e realizar operações com os dados do localStorage

---

## 🧭 Como Utilizar os Services no Front-end (React)

Para usar qualquer Service dentro de um componente React, nós precisamos seguir 3 etapas simples: **Importar**, **Instanciar** e **Chamar os métodos** (geralmente dentro de eventos ou do `useEffect`).

### 📝 Exemplo 1: Listando Dados na Tela (Usando `findAll`)
Quando precisamos carregar dados assim que a tela abre, usamos o `useEffect` para buscar os dados do Service e salvar no estado do React.

```jsx
import { useEffect, useState } from 'react';
import { UsuarioService } from '../services/UsuarioService.mjs';

// 1. Instancie o service FORA do componente para evitar recriações na memória
const usuarioService = new UsuarioService();

export function ListaUsuarios() {
  const [usuarios, setUsuarios] = useState([]);

  useEffect(() => {
    // 2. Chama o método do service para buscar os dados locais
    const dados = usuarioService.findAll();
    setUsuarios(dados);
  }, []);

  return (
    <div>
      <h2>Usuários Cadastrados</h2>
      <ul>
        {usuarios.map(user => (
          <li key={user.id}>{user.nome} ({user.email})</li>
        ))}
      </ul>
    </div>
  );
}
```

### 📝 Exemplo 2: Salvando Dados de um Formulário (Usando `save`)
Quando o usuário envia um formulário, capturamos os dados com `FormData` e passamos o objeto direto para o método `save`. **Não se preocupe com o ID, o Service gera ele sozinho de forma sequencial!**

```jsx
import { UsuarioService } from '../services/UsuarioService.mjs';

const usuarioService = new UsuarioService();

export function FormCadastro() {
  const handleSubmit = (e) => {
    e.preventDefault();
    
    // Captura todos os inputs do formulário como um objeto literal
    const dadosFormulario = Object.fromEntries(new FormData(e.target));
    
    // Envia o objeto para ser salvo no localStorage
    usuarioService.save(dadosFormulario);
    
    alert("Usuário cadastrado com sucesso!");
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" name="nome" placeholder="Nome" required />
      <input type="email" name="email" placeholder="E-mail" required />
      <button type="submit">Cadastrar</button>
    </form>
  );
}
```

---

## 🚨 Resumo de Comandos Rápidos (Cheatsheet)

| Operação | Como chamar no Componente |
| :--- | :--- |
| **Listar Tudo** | `meuService.findAll()` |
| **Criar Novo** | `meuService.save({ nome: "Teste" })` *(Sem passar ID!)* |
| **Atualizar** | `meuService.update(id, { nome: "Modificado" })` |
| **Deletar** | `meuService.deleteById(id)` |