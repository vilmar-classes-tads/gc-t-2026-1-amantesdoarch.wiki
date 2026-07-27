**ID:** CT-13

**Título:** Listagem de projetos — Gestor/Diretor tenta manipular filtro de Campus para visualizar dados de outro Campus

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Gestor/Diretor" vinculado ao Campus Recife
* Devem existir projetos cadastrados vinculados a outro Campus (ex: Campus Caruaru)

**Dados:**
* Perfil: Gestor/Diretor — Campus Recife
* Parâmetro manipulado: Campus = Campus Caruaru

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário altera manualmente o parâmetro de filtro de Campus na URL/requisição para um Campus diferente do seu | O sistema ignora/rejeita a tentativa e mantém a listagem restrita ao Campus Recife, ou retorna erro de acesso não autorizado |
| 2 | Usuário verifica a listagem resultante | Nenhum projeto do Campus Caruaru é exibido |