**ID:** CT-14

**Título:** Tentativa de cadastro de edital com Data de Início da Avaliação maior que a Data de Fim

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil de administrador
* O usuário deve estar na tela de cadastro de Editais

**Dados:**
* Título: Edital de Apoio a Eventos
* Número: 03
* Ano: 2026
* Início Submissão: 01/08/2026
* Fim Submissão: 15/08/2026
* Início Avaliação: 30/09/2026
* Fim Avaliação: 01/09/2026 (Inválida)

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche os dados do edital, informando uma data de início de avaliação posterior à data de fim | Os dados são preenchidos no formulário |
| 2 | Usuário clica no botão salvar/cadastrar | O sistema não realiza o cadastro e exibe a mensagem de erro: "A data de início da avaliação não pode ser maior que a data de fim". Os dados preenchidos são mantidos na tela. |