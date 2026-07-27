**ID:** CT-06

**Título:** Tentativa de cadastro com senha menor que 6 caracteres

**Pré-condições:** 
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários

**Dados:**
* Nome Completo: Rafael Lima
* CPF: 123.123.123-12
* E-mail Institucional: rafael@recife.ifpe.edu.br
* Senha: 12345
* Campus: Recife
* Área de Formação: Engenharia Civil
* Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios, porém insere uma senha com 5 caracteres | Os dados são preenchidos no formulário |
| 2 | Usuário clica no botão cadastrar | O sistema não realiza o cadastro e exibe a mensagem de erro: "A senha deve conter no mínimo 6 caracteres". O usuário permanece na página e os dados são mantidos. |