**ID:** CT-35

**Título:** Listagem de projetos — Download de anexos e planos por usuário que não é dono do projeto

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Admin Geral" ou "Gestor/Diretor"
* Deve existir ao menos um projeto de outro usuário contendo anexos e plano de trabalho

**Dados:**
* Projeto: "Inclusão Digital para Terceira Idade - Módulo 2" (não pertence ao usuário logado)

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário acessa a listagem de projetos e localiza um projeto que não é de sua autoria | O sistema exibe o botão de "Download" para os anexos e o plano de trabalho do projeto, mesmo o usuário não sendo o dono |
| 2 | Usuário clica no botão de Download | O sistema realiza o download do(s) arquivo(s) (anexos e/ou plano) com sucesso |
| 3 | Usuário sem perfil administrativo (ex: proponente comum, não dono do projeto) tenta acessar o mesmo botão | O sistema não exibe ou bloqueia o botão de Download, respeitando as permissões do perfil |