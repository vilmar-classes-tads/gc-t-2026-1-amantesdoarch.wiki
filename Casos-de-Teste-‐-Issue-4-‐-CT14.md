**ID:** CT-14

**Título:** Listagem de projetos — Gestor/Diretor não visualiza projetos em etapa fora de sua responsabilidade

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Gestor/Diretor" vinculado ao Campus Recife
* Deve existir um projeto do Campus Recife cujo status já avançou para uma etapa que não é de responsabilidade do Gestor (ex: Aprovação Final pela Reitoria)

**Dados:**
* Perfil: Gestor/Diretor — Campus Recife
* Projeto com status: Aprovação Final

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário (Gestor/Diretor) acessa a listagem de projetos do seu Campus | O sistema não exibe o projeto cujo status pertence a uma etapa fora de sua alçada |
| 2 | Usuário tenta acessar o projeto diretamente pela URL | O sistema bloqueia o acesso ou exibe mensagem de que o projeto não está disponível para o seu perfil |