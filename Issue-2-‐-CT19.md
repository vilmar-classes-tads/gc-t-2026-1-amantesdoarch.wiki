**ID:** CT-19

**Título:** Visualização de projeto já submetido (Bloqueio de edição)

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado
* O usuário deve ter um projeto previamente submetido com status diferente de "Correção" (ex: "Submetido", "Em Avaliação" ou "Aprovado")

**Dados:**
* N/A

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário acessa a sua lista de projetos e clica para visualizar/editar um projeto que está no status "Submetido" | O sistema carrega a tela com os detalhes do projeto |
| 2 | Usuário tenta interagir com os campos do formulário (Título, Resumo, etc.) | Todos os campos do projeto são exibidos em modo de apenas leitura (desabilitados) e o botão de salvar/submeter não está visível ou está bloqueado, impedindo qualquer alteração. |