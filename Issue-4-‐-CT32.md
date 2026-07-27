**ID:** CT-32

**Título:** Listagem de projetos — Filtros disponíveis para Admin Geral (Edital, Campus, Área, Status)

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Admin Geral"
* Devem existir projetos com diferentes combinações de Edital, Campus, Área e Status

**Dados:**
* Filtro Edital: "Edital 01/2026"
* Filtro Campus: "Campus Recife"
* Filtro Área: "Inclusão Digital"
* Filtro Status: "Em Correção"

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário acessa a listagem de projetos e localiza os campos de filtro | O sistema exibe os filtros disponíveis: Edital, Campus, Área e Status |
| 2 | Usuário seleciona um valor em cada filtro (Edital, Campus, Área, Status) e aplica | O sistema atualiza a listagem exibindo apenas os projetos que atendem simultaneamente a todos os critérios selecionados |
| 3 | Usuário remove os filtros aplicados | O sistema retorna a exibir a listagem completa de projetos