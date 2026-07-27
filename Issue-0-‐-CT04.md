**ID:** CT-04

**Título:** Tentativa de cadastro com CPF já existente

**Pré-condições:** 
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários
* O CPF informado já deve possuir um cadastro ativo no banco de dados

**Dados:**
* Nome Completo: Ana Souza
* CPF: 111.222.333-44
* E-mail Institucional: ana@recife.ifpe.edu.br
* Senha: 12345678
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios corretamente, utilizando um CPF já existente | Os dados são preenchidos no formulário |
| 2 | Usuário clica no botão cadastrar | O sistema não realiza o cadastro e exibe uma mensagem de erro (ex: "O CPF informado já está cadastrado em nosso sistema"). O usuário permanece na página de cadastro e os dados já preenchidos no formulário são mantidos intactos. |