# 📚 Lista de Estudos — AP1 Front-End

Projeto desenvolvido para a **Avaliação Parcial 1 (AP1)** da disciplina de **Aplicações Front-End**.

---

## 🎯 Objetivo

Construir uma lista de estudos dinâmica que permite ao usuário:

- Adicionar itens manualmente com validação de formulário
- Buscar sugestões de atividades consumindo a API externa [JSONPlaceholder](https://jsonplaceholder.typicode.com)
- Remover itens da lista
- Recarregar a última busca feita na API

---

## 🗂️ Estrutura do Projeto

```
/
├── index.html
└── assets/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js
```

---

## 🚀 Funcionalidades

### ✏️ Adição Manual
O usuário digita o nome de uma atividade e clica em **Adicionar**. O campo é validado antes de inserir na lista — títulos vazios ou com menos de 3 caracteres são rejeitados com mensagem de erro.

### 🌐 Sugestões via API
O usuário informa um **User ID** (de 1 a 10) ou deixa o campo em branco e clica em **Buscar Sugestões**. A aplicação consome o endpoint `/todos` da JSONPlaceholder e adiciona os itens retornados na lista, exibindo também o status (concluída / pendente) de cada tarefa.

### 🔄 Recarregar Última Busca
O botão **Recarregar última busca** repete exatamente a última requisição feita à API, sem precisar preencher o formulário novamente.

### 🗑️ Remoção de Itens
Cada item da lista possui um botão **Remover**. A remoção utiliza **delegação de eventos** no elemento pai `<ul>`, evitando múltiplos listeners.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura semântica da página |
| CSS3 | Estilização e responsividade |
| JavaScript (ES6+) | Lógica, manipulação de DOM e requisições |
| Fetch API / async-await | Consumo da API externa |
| JSONPlaceholder | API pública de mock para os todos |

---

## 💡 Conceitos Aplicados

- Manipulação de DOM (`createElement`, `appendChild`, `replaceChildren`)
- Eventos (`addEventListener`, `preventDefault`)
- Delegação de eventos
- Validação de formulário
- JavaScript assíncrono (`async/await`, `fetch`)
- Consumo de API REST externa
- Gerenciamento de estado simples com array

---

## ▶️ Como Executar

Basta abrir o arquivo `index.html` diretamente no navegador — não é necessário nenhum servidor ou instalação.

```bash
# Opcionalmente, com Live Server no VS Code:
# Clique com o botão direito em index.html → "Open with Live Server"
```

---

## 🌍 Deploy

Projeto disponível via **GitHub Pages**:  
🔗 `https://github.com/rodrygords/AP1-aplicacoes-front-end`

---


Desenvolvido por **Rodrygo de Souza** — Turma 2026/1 terça
Disciplina: Aplicações Front-End
