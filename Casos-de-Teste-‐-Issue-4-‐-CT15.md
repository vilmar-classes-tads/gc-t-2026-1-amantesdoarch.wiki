**ID:** CT-15

**Título:** Listagem de projetos — Sessão expirada/usuário deslogado tenta acessar a listagem

**Pré-condições:**
* O sistema deve estar acessível
* O usuário possui uma sessão expirada ou não está autenticado

**Dados:**
* N/A

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário (sem sessão ativa) tenta acessar a URL da listagem de projetos diretamente | O sistema redireciona o usuário para a tela de login, sem exibir qualquer dado de projeto |
| 2 | Usuário realiza login novamente | O sistema redireciona corretamente para a listagem (ou tela inicial), respeitando as permissões do perfil autenticado |