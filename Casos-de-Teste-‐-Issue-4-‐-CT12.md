**ID:** CT-12

**Título:** Listagem de projetos — Usuário sem perfil administrativo tenta acessar a listagem administrativa

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil comum (ex: Proponente), sem privilégios de Admin Geral ou Gestor/Diretor

**Dados:**
* Perfil: Proponente

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário tenta acessar diretamente a rota/URL da listagem administrativa de projetos | O sistema bloqueia o acesso e exibe mensagem de acesso não autorizado (ex: "Você não tem permissão para acessar esta página") |
| 2 | Usuário verifica o menu do sistema | A opção de listagem administrativa não é exibida no menu para esse perfil |
