**ID:** CT-07
**Título:** Tentativa de adicionar membro sem preencher o CPF

**Pré-condições:**
* O sistema deve estar acessível e o usuário autenticado.
* O usuário deve estar na tela de gerenciamento de "Equipe".

**Dados:**
* **Nome:** Carlos Eduardo
* **CPF:** 
* **Função:** Pesquisador
* **CH (Carga Horária):** 40h

| Passo | Ação/Passos | Resultado Esperado |
|---|---|---|
| 1 | Usuário clica na opção de "Adicionar Membro" | O sistema exibe o formulário de cadastro de membro |
| 2 | Usuário preenche os campos Nome, Função e CH com dados válidos | Os dados são inseridos corretamente nos campos |
| 3 | Usuário clica em "Salvar" | O sistema exibe uma mensagem informando que ainda falta preencher o campo "CPF" |