# Lista de Estudos — AP1 Front-End

Aplicação web desenvolvida para a Avaliação Parcial 1 (AP1) da disciplina de Aplicações Front-End. O projeto consiste em uma lista de estudos dinâmica que permite cadastrar e remover atividades, além de buscar sugestões de tarefas em uma API externa.

## Descrição

A aplicação reúne atividades de estudo em uma lista interativa. O usuário pode adicionar itens manualmente, consultar tarefas fornecidas pela API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com) e repetir a última busca realizada.

O projeto foi construído com HTML, CSS e JavaScript, com foco na prática de manipulação do DOM, validação de formulários, eventos e consumo assíncrono de uma API REST.

## Funcionalidades

- **Adição manual:** permite cadastrar uma atividade após validar o campo. Títulos vazios ou com menos de três caracteres são rejeitados com uma mensagem de erro.
- **Sugestões via API:** busca tarefas no endpoint `/todos` da JSONPlaceholder. A consulta pode ser filtrada por um User ID de 1 a 10 ou realizada sem preencher esse campo.
- **Exibição de status:** identifica cada tarefa retornada pela API como concluída ou pendente.
- **Recarregamento da última busca:** repete a requisição mais recente sem exigir um novo preenchimento do formulário.
- **Remoção de itens:** disponibiliza um botão para excluir individualmente cada atividade da lista.

## Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
| --- | --- |
| HTML5 | Estrutura semântica da página |
| CSS3 | Estilização e responsividade |
| JavaScript (ES6+) | Lógica da aplicação e manipulação do DOM |
| Fetch API e `async/await` | Requisições assíncronas à API externa |
| JSONPlaceholder | API pública utilizada como fonte de tarefas |

## Como executar localmente

Não é necessário instalar dependências nem configurar um servidor. Para executar o projeto:

1. Clone o repositório:

   ```bash
   git clone https://github.com/rodrygords/AP1-aplicacoes-front-end.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd AP1-aplicacoes-front-end
   ```

3. Abra o arquivo `index.html` no navegador.

Como alternativa, o arquivo pode ser aberto com a extensão Live Server no Visual Studio Code.

## Conceitos praticados

- Manipulação do DOM com `createElement`, `appendChild` e `replaceChildren`
- Eventos com `addEventListener` e `preventDefault`
- Delegação de eventos no elemento pai da lista
- Validação de formulário
- JavaScript assíncrono com `async/await` e `fetch`
- Consumo de API REST externa
- Gerenciamento de estado simples com array

## Acesse o projeto

O projeto está publicado no GitHub Pages:

**[Visualizar a aplicação](https://rodrygords.github.io/AP1-aplicacoes-front-end/)**

---

Desenvolvido por **Rodrygo de Souza** — Turma 2026/1 (terça-feira)

Disciplina: Aplicações Front-End
