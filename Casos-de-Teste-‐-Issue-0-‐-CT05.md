**ID:** CT-05

**Título:** Tentativa de cadastro com E-mail já existente

**Pré-condições:** 
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários
* O E-mail informado já deve estar vinculado a outro usuário no banco de dados

**Dados:**
* Nome Completo: Fernando Costa
* CPF: 999.888.777-66
* E-mail Institucional: maria@recife.ifpe.edu.br
* Senha: senha123
* Campus: Recife
* Área de Formação: Redes de Computadores
* Titulação: Graduação

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios corretamente, utilizando um E-mail já existente | Os dados são preenchidos no formulário |
| 2 | Usuário clica no botão cadastrar | O sistema não realiza o cadastro e exibe uma mensagem de erro (ex: "O E-mail informado já está em uso"). O usuário permanece na página de cadastro e os dados já preenchidos no formulário são mantidos. |