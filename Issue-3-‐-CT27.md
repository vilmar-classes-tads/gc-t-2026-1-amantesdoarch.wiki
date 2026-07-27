**ID:** CT-27

**Título:** Adição de plano de trabalho para bolsista/voluntário com sucesso

**Pré-condições:**

* O sistema deve estar acessível e o usuário autenticado.
* O usuário deve estar na tela de gerenciamento de "Planos de Trabalho".
* A quantidade atual de planos deve ser menor que 4.
* O membro (bolsista ou voluntário) deve estar previamente cadastrado na equipe.

**Dados:**
* **Tipo:** Bolsista
* **Membro Associado:** Ana Clara Souza
* **Descrição do Plano:** Desenvolvimento de módulo de testes automatizados

| Passo | Ação/Passos | Resultado Esperado |
|---|---|---|
| 1 | Usuário clica em "Adicionar Plano de Trabalho" | O sistema exibe o formulário para criação de plano |
| 2 | Usuário seleciona o membro bolsista/voluntário e preenche as informações do plano | Os dados são preenchidos corretamente |
| 3 | Usuário clica em "Salvar" | O sistema cria o plano de trabalho, associa ao membro, exibe mensagem de sucesso e atualiza a lista de planos |
