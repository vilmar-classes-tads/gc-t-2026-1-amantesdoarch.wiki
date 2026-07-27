**ID:** CT-26

**Título:** Remoção de membro da equipe com sucesso

**Pré-condições:**

* O sistema deve estar acessível e o usuário autenticado.
* O usuário deve estar na tela de gerenciamento de "Equipe".
* Deve existir ao menos um membro cadastrado na equipe.

**Dados:**
* **Membro Alvo:** Carlos Eduardo (cadastrado no CT-03)

| Passo | Ação/Passos | Resultado Esperado |
|---|---|---|
| 1 | Na listagem de membros, o usuário clica no botão "Remover" (ou ícone de lixeira) correspondente ao membro alvo | O sistema exibe um modal ou alerta de confirmação de exclusão |
| 2 | Usuário confirma a exclusão clicando em "Sim" ou "Confirmar" | O sistema remove o membro, exibe uma mensagem de sucesso e atualiza a listagem, não exibindo mais o membro removido |
