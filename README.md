# 💸 RachaAí - Dashboard de Finanças Coletivas
- Componentização
- Responsividade
- Heurísticas de UX
- Visibilidade do status do sistema

---

# 🖥️ Funcionalidades

- Cards de resumo financeiro
- Lista de grupos de gastos
- Componente reutilizável GrupoCard
- Botão de ação rápida (FAB)
- Campo de busca dinâmica
- Tratamento de lista vazia

---

# 🧩 Componentização

O componente `GrupoCard.razor` foi criado para reutilizar a estrutura visual dos grupos financeiros.

Cada card apresenta:

- Nome do grupo
- Categoria
- Valor formatado em real
- Indicador visual de débito/crédito

---

# 🎨 Hierarquia Visual

A hierarquia visual do wireframe criado no Miro foi transposta para o Blazor utilizando:

- Cards maiores para informações principais
- Cores verde e vermelha para feedback financeiro
- Organização em Grid do Bootstrap
- Espaçamentos e sombras para destaque visual

---

# ⚠️ Maior Dificuldade Técnica

O maior desafio foi componentizar o `GrupoCard`, principalmente na passagem de parâmetros entre a página Dashboard e o componente reutilizável.

Também foi necessário tratar corretamente a exibição condicional das cores utilizando `text-success` e `text-danger`.

---

# 🛠️ Tecnologias Utilizadas

- Blazor
- C#
- .NET
- Bootstrap 5

---

# ▶️ Como Executar

dotnet run

Depois:

https://localhost:xxx

---

#Aluna:

Gabriella Letícia Oliveira das Chagas

