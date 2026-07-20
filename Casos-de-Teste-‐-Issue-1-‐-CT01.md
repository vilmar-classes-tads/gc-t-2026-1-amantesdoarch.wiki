**ID:** CT-01

**Título:** Cadastro de edital com sucesso utilizando datas válidas

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil de administrador
* O usuário deve estar na tela de cadastro de Editais

**Dados:**
* Título: Edital de Extensão PIBIC
* Número: 01
* Ano: 2026
* Início Submissão: 01/08/2026
* Fim Submissão: 31/08/2026
* Início Avaliação: 05/09/2026
* Fim Avaliação: 20/09/2026

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados do edital garantindo que as datas de início são anteriores às datas de fim | Os dados são preenchidos no formulário |
| 2 | Usuário clica no botão salvar/cadastrar | O sistema valida as informações, salva o edital no banco de dados, exibe uma mensagem de sucesso e redireciona o usuário para a listagem de editais na área administrativa. |