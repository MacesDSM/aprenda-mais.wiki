# Back-End (Services e localStorage)
## Arquitetura de Dados e Camada de Services

Como o escopo deste projeto não utiliza um banco de dados externo ou API REST, desenvolvemos uma camada de **Services** em JavaScript Vanilla para simular o back-end. Essa camada atua como intermediária entre a interface (React) e a persistência local do navegador (`localStorage`).

### Objetivos da Arquitetura

* **Desacoplamento:** Isolar as regras de negócio e a manipulação de dados dos componentes visuais do React.
* **Reutilização de Código:** Evitar repetição de lógica CRUD através de herança orientada a objetos.
* **Escalabilidade:** Permitir que, em futuras versões do projeto, o `localStorage` seja substituído por chamadas `fetch` ou `axios` para uma API real sem a necessidade de alterar as telas do front-end.

---

### Estrutura de Classes

A arquitetura é baseada em uma classe mãe genérica (`BaseService`) e classes especialistas para cada entidade do sistema.

#### 1. `BaseService` (Classe Base)
Centraliza todas as operações padrão de persistência no `localStorage`. Ao ser instanciada por uma classe filha, recebe a chave (`key`) que funciona como o nome da "tabela" no armazenamento local.

* **`bootstrap()`:** Verifica se a chave já existe no `localStorage`. Caso não exista, inicializa o registro com um array vazio (`[]`).
* **`findAll()`:** Busca os dados armazenados na chave correspondente, converte de JSON para objeto JavaScript e retorna a lista completa.
* **`findById(id)`:** Localiza e retorna um único registro pelo seu identificador numérico.
* **`save(request)`:** Calcula automaticamente o próximo ID sequencial, anexa ao objeto recebido, salva na lista atualizada e retorna o registro criado.
* **`update(id, request)`:** Localiza o registro pelo ID e mescla os novos dados mantendo a integridade do identificador original.
* **`deleteById(id)`:** Remove o registro correspondente ao ID informado.
* **`count()`:** Retorna a quantidade total de registros armazenados naquela entidade.

#### 2. Services Especializados
Cada entidade da modelagem possui seu próprio Service, herdando os métodos da `BaseService` via `extends`:

* **`CursoService` & `CategoriaCursoService`:** Gerenciam o catálogo de cursos e suas respectivas categorias.
* **`UsuarioService`:** Gerencia o cadastro geral de usuários e atua como orquestrador para os perfis específicos.
* **`EstudanteService`, `AutorService` & `AdminService`:** Armazenam os dados exclusivos de cada perfil.

---

### Relacionamento de Usuários (Herança 1:1)

Para representar a especialização de usuários (Admin, Autor e Estudante) no `localStorage`, o `UsuarioService` implementa um fluxo coordenado no método `save()`:

1. **Validação:** Verifica se o `tipoUsuario` informado é válido através de expressão regular.
2. **Persistência Geral:** Salva os dados comuns (`nome`, `email`, `senha`, `tipoUsuario`) na tabela `"usuario"` através do `super.save()`, gerando um `id` único.
3. **Delegação por Perfil:** Utiliza uma estrutura de despacho (`#executarPorTipoUsuario`) para acionar o Service especialista correspondente (`AutorService` ou `EstudanteService`), repassando exatamente o mesmo `id` gerado na etapa anterior para manter o vínculo `1:1`.

## Arquitetura de Filtros: Padrão Specifications & Builder

Para evitar lógicas complexas de filtragem e ordenação espalhadas pelos componentes visuais do React, implementamos uma camada de **Specifications**. Essa arquitetura combina o conceito de especificações de busca com o **Builder Pattern (Interface Fluente)**, permitindo encadear múltiplos critérios de forma legível e modular.

---

## Como a Arquitetura Funciona

A estrutura é composta por uma classe base genérica (`BaseSpecifications`) e classes especialistas para cada domínio (como `CursoSpecifications`).

#### 1. Fluxo de Execução (Fluent Interface)
1. **Inicialização (`constructor`):** Recebe a lista inicial de objetos (geralmente vinda de um `Service`, como `cursoService.findAll()`).
2. **Encadeamento de Filtros (`spec...`):** Cada método de filtro modifica ou filtra o estado interno da lista e retorna a própria instância (`return this`), permitindo chamar vários filtros em sequência.
3. **Finalização (`build()`):** Encerra o encadeamento e devolve o array final (`Array<T>`) pronto para ser renderizado na tela.

---

### Exemplo de Implementação

### Classe Especialista (`CursoSpecifications`)
Cada método encapsula uma regra específica de filtro ou ordenação, tratando inclusive casos em que o parâmetro da URL (`searchParams`) vem nulo ou vazio:

```javascript
export class CursoSpecifications extends BaseSpecifications {
  constructor(listaInicial) {
    super(listaInicial);
  }

  /**
   * Filtra os cursos pelo ID da categoria, caso o parâmetro seja informado.
   */
  specCategoriaId(categoriaId) {
    if (categoriaId) {
      this.lista = this.lista.filter(
        (curso) => curso.categoria && curso.categoria.id == categoriaId
      );
    }
    return this;
  }

  /**
   * Ordena a lista por data de criação (crescente ou decrescente).
   */
  specOrdemByData(ordem = "asc") {
    if (ordem === "desc") {
      this.lista = [...this.lista].sort((a, b) => b.dataCriacao - a.dataCriacao);
    } else {
      this.lista = [...this.lista].sort((a, b) => a.dataCriacao - b.dataCriacao);
    }
    return this;
  }
}
```

---

### Consumo no Front-end (React + URL SearchParams)

Nos componentes de listagem, as *Specifications* se integram diretamente com os parâmetros de busca da URL (`useSearchParams`), mantendo o código da interface limpo:

```javascript
// Busca a base completa no Service e aplica os filtros dinâmicos da URL
const listaCompleta = cursoService.findAll();

const cursosFiltrados = new CursoSpecifications(listaCompleta)
  .specOrdemByData(searchParams.get("ordem") || "asc")
  .specCategoriaId(searchParams.get("categoriaId"))
  .build();
```

### Vantagens dessa Abordagem
* **Código Declarativo:** Basta ler a cadeia de métodos para entender exatamente quais regras estão sendo aplicadas na tela.
* **Segurança contra Parâmetros Vazios:** Se o usuário não selecionar uma categoria na interface, o método `specCategoriaId(null)` simplesmente ignora o filtro e passa a lista adiante sem quebrar o encadeamento.
* **Fácil Manutenção:** Para criar um novo filtro (ex: `specBuscaPorTitulo`), basta adicionar um novo método na classe sem alterar os componentes React existentes.


---
## Exemplo de Consumo no Front-end

Nos componentes React, os Services são instanciados fora do ciclo de renderização para otimizar o uso de memória e consumidos dentro de eventos ou hooks:

```jsx
import { useEffect, useState } from 'react';
import { CursoService } from '../services/CursoService.mjs';

const cursoService = new CursoService();

export function VitrineCursos() {
  const [cursos, setCursos] = useState([]);

  useEffect(() => {
    // Carrega os cursos do localStorage ao montar o componente
    const listaCursos = cursoService.findAll();
    setCursos(listaCursos);
  }, []);

  const handleCadastrar = (novoCurso) => {
    // Salva o novo registro sem precisar informar o ID manualmente
    cursoService.save(novoCurso);
    setCursos(cursoService.findAll());
  };

  return (
    // Renderização da interface...
  );
}
```

---

## Carga Inicial de Dados (Mock)

Para facilitar testes e demonstrações, o sistema conta com uma rotina de inicialização (`mock()`) executada no ponto de entrada da aplicação (`main.jsx`). Ela verifica via `service.count()` se a base local possui apenas o administrador padrão e, em caso positivo, popula automaticamente as entidades com dados fictícios de cursos, categorias, autores e estudantes.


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