**ID:** CT-03

**Título:** Listagem de projetos — Filtro individual por Status

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Admin Geral"
* Devem existir projetos com status distintos (ex: "Em Análise", "Em Correção", "Aprovado", "Reprovado")

**Dados:**
* Filtro Status: "Aprovado"

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário acessa a listagem de projetos | O sistema exibe todos os projetos cadastrados |
| 2 | Usuário seleciona o filtro Status = "Aprovado" e aplica | O sistema exibe somente os projetos cujo status é "Aprovado" |