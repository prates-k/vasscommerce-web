# VassCommerce Web

Painel em React para o catálogo do **VassCommerce**. Ele consome a VassCommerce API (Spring Boot) para listar, filtrar, cadastrar, editar e excluir produtos.

Projeto feito no Laboratório de Programação FullStack (aulas 11 a 16).

## Telas

### Vitrine

- Lista os produtos em cartões, com a categoria, o nome, a descrição, o preço e o estoque.
- Produtos em promoção mostram o selo "Promoção" e o preço antigo riscado. Produtos sem estoque mostram "Esgotado".
- **Filtro por categoria:** faz uma nova requisição à API (`GET /api/produtos?categoriaId=...`).
- **Busca pelo nome:** filtra o que já está na tela, sem nova requisição.
- Mostra "Carregando produtos...", a mensagem de erro (por exemplo, com a API desligada) ou "Nenhum produto encontrado.".
- Cada cartão tem os botões **Editar** e **Excluir**. A exclusão pede confirmação, chama o `DELETE` e tira o cartão da lista sem buscar tudo de novo.
- Um aviso verde confirma quando um produto é salvo ou excluído.

### Formulário de produto

- O mesmo formulário serve para **cadastrar** (`POST`) e para **editar** (`PUT`). Na edição, ele já vem preenchido com o produto atual (`GET /api/produtos/{id}`).
- Antes de enviar, o front confere se os campos obrigatórios estão preenchidos.
- Os erros de validação da API (**400**) aparecem embaixo de cada campo. Os erros de regra de negócio (**422**, por exemplo uma promoção maior que o preço) aparecem no topo.

## Pré-requisitos

- Node.js 22 ou 24 (com npm)
- JDK 17 ou mais novo (só para rodar a API)

## Como rodar

### 1. Suba a API

Na pasta onde está o `vasscommerce-api.jar`:

```bash
java -jar vasscommerce-api.jar
```

A API sobe em `http://localhost:8080` e guarda os dados em memória. Cada vez que ela reinicia, voltam os dados de exemplo (5 categorias e 10 produtos). A documentação interativa fica em `http://localhost:8080/swagger-ui.html`.

### 2. Rode o front

Em outro terminal, na pasta deste projeto:

```bash
npm install
npm run dev
```

Abra `http://localhost:5173`. O Vite repassa para a API tudo o que começa com `/api` (proxy configurado em `vite.config.js`), então não há problema de CORS.

### Outros comandos

```bash
npm run lint      # verifica o código com o oxlint
npm run build     # gera a versão de produção em dist/
npm run preview   # serve o dist/ em http://localhost:4173 (também com o proxy)
```

## Organização das pastas

O projeto segue o padrão *feature-first*. O alias `@` aponta para `src/`.

```
src/
  App.jsx                 navegação entre telas (estado) e aviso global
  main.jsx
  index.css               estilos globais
  shared/                 o que qualquer feature pode usar
    api/http.js           request(): a única função que chama fetch; ApiError
    components/           Aviso, Cabecalho, Campo (+ index.js)
    utils/formatarMoeda.js  brl()
  features/
    catalogo/             tudo sobre produtos e categorias
      index.js            exporta as páginas da feature
      services/           chamadas HTTP (categorias e produtos)
      hooks/              useProdutos, useCategorias, useProduto
      components/         ProdutoCard (CSS Module), ListaProdutos, FiltroProdutos, ProdutoForm
      pages/              CatalogoPage, ProdutoFormPage
      utils/              conversão formulário <-> DTO e validação mínima
```
