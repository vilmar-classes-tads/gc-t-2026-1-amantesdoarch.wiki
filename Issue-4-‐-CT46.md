**ID:** CT-46

**Título:** Listagem de projetos — Falha ao realizar download de anexo/plano inexistente ou corrompido

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Admin Geral" ou "Gestor/Diretor"
* Deve existir um projeto cujo arquivo de anexo/plano foi removido ou está corrompido no armazenamento

**Dados:**
* Projeto: Inclusão Digital para Terceira Idade - Módulo 2 (arquivo indisponível no storage)

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário clica no botão de Download do anexo/plano do projeto | O sistema exibe mensagem de erro informando que o arquivo não está disponível (ex: "Arquivo não encontrado" ou "Erro ao baixar o arquivo"), sem travar a aplicação |
| 2 | Usuário retorna à listagem de projetos | O sistema continua funcionando normalmente, permitindo nova navegação/ação |