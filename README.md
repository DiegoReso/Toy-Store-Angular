<h1 align="center">🧸 Toy Store</h1>

<p align="center">
  CRUD de uma loja de brinquedos feito com Angular 17 (standalone components, signals e Angular Material) consumindo uma API REST.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-17-DD0031?logo=angular&logoColor=white" alt="Angular 17" />
  <img src="https://img.shields.io/badge/Angular_Material-17-3F51B5?logo=materialdesign&logoColor=white" alt="Angular Material" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/RxJS-7-B7178C?logo=reactivex&logoColor=white" alt="RxJS" />
  <img src="https://img.shields.io/badge/JSON_Server-API_fake-000000?logo=json&logoColor=white" alt="JSON Server" />
</p>

---

## 📌 Sobre o projeto

O **Toy Store** é um catálogo de brinquedos com **cadastro, listagem, edição e exclusão** de produtos. Cada brinquedo tem nome, marca e preço, e é exibido em um card do Angular Material.

O objetivo foi praticar o **Angular moderno (v17)**: tudo com **standalone components** (sem `NgModule`), **injeção com `inject()`**, **signal inputs**, **lazy loading** de rotas e **resolvers funcionais**.

## ✨ Funcionalidades

- **Listagem** dos brinquedos em cards (Angular Material)
- **Cadastro** com formulário reativo e campos obrigatórios
- **Edição**: os dados do brinquedo são carregados por um **resolver** antes de a tela abrir
- **Exclusão** direto pelo card, com atualização imediata da lista
- **Snackbar** de confirmação ao cadastrar e editar
- **Menu lateral** (drawer) e toolbar com Angular Material

## 🧠 Conceitos de Angular aplicados

| Conceito | Onde |
|---|---|
| **Standalone components** | Todos os componentes, com `bootstrapApplication` e `app.config.ts` |
| **`inject()`** no lugar de injeção pelo construtor | Service, componentes e resolver |
| **Signal inputs** (`input.required<Toy>()`) + **`computed()`** | `ToycardComponent` |
| **Lazy loading** com `loadComponent` | Rotas `create-toy` e `edit-toy/:id` |
| **Resolver funcional** | Rota `edit-toy/:id` busca o brinquedo antes de renderizar |
| **Reactive Forms** tipados (`FormControl<string>`, `nonNullable`) | Telas de cadastro e edição |
| **`@Output` / `EventEmitter`** | Card emite editar/excluir para a lista |
| **Tipos utilitários do TypeScript** (`Omit<Toy, 'id'>`) | Payload de criação/edição |
| **Proxy do dev server** | `/api` redirecionado para a API local |

## 🛠️ Tecnologias

- [Angular 17](https://angular.dev/) + Angular CLI
- [Angular Material](https://material.angular.io/) (Card, Form Field, Input, Button, Toolbar, Sidenav, Snackbar)
- TypeScript e RxJS
- [JSON Server](https://github.com/typicode/json-server) como API REST fake

## 🗂️ Estrutura

```
src/app/
├── components/
│   ├── list-cards/      # Página inicial com a lista de brinquedos
│   ├── toycard/         # Card de um brinquedo (signal input)
│   ├── create/          # Formulário de cadastro (lazy)
│   ├── edit/            # Formulário de edição (lazy + resolver)
│   └── interfaces/      # Toy e ToyPayload
├── partials/header/     # Toolbar e menu lateral
├── services/
│   └── toys.service.ts  # Chamadas HTTP (GET, POST, PUT, DELETE)
├── app.routes.ts
└── app.config.ts
db.json                  # Banco do JSON Server
proxy.config.json        # /api → http://localhost:3000
```

## 🚀 Como rodar

**Pré-requisito:** Node.js 18+.

```bash
# 1. Clone o repositório
git clone https://github.com/DiegoReso/Toy-Store-Angular.git
cd Toy-Store-Angular

# 2. Instale as dependências
npm install

# 3. Suba a API fake (porta 3000)
npx json-server db.json

# 4. Em outro terminal, rode o front-end (porta 4200)
npm start
```

Acesse **http://localhost:4200**.

> O front chama `/api/products`, e o proxy do `ng serve` (`proxy.config.json`) encaminha para `http://localhost:3000/products`.

## 🔌 Endpoints consumidos

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/products` | Lista os brinquedos |
| `GET` | `/api/products/:id` | Busca um brinquedo |
| `POST` | `/api/products` | Cadastra |
| `PUT` | `/api/products/:id` | Atualiza |
| `DELETE` | `/api/products/:id` | Remove |

## 🔮 Melhorias futuras

- [ ] Trocar as imagens aleatórias (serviço do Unsplash descontinuado) por um campo de URL no cadastro
- [ ] Confirmação antes de excluir
- [ ] Testes unitários dos componentes e do service
- [ ] Carrinho de compras para o botão "Comprar"

## 👨‍💻 Autor

Feito por **Diego Reis**: [GitHub](https://github.com/DiegoReso)
