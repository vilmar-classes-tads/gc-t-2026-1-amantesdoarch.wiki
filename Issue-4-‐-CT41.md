**ID:** CT-41

**Título:** Listagem de projetos — Filtros aplicados sem resultados correspondentes

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Admin Geral"
* Deve existir uma combinação de filtros que não corresponda a nenhum projeto cadastrado

**Dados:**
* Filtro Edital: Edital 02/2026
* Filtro Campus: Campus Caruaru
* Filtro Área: Sustentabilidade
* Filtro Status: Reprovado

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário acessa a listagem de projetos e aplica a combinação de filtros que não retorna nenhum projeto | O sistema exibe uma mensagem informativa (ex: "Nenhum projeto encontrado para os filtros selecionados"), sem erro ou tela em branco |
| 2 | Usuário remove/limpa os filtros | O sistema volta a exibir a listagem completa normalmente |