**ID:** CT-11

**Título:** Tentativa de cadastro faltando o campo obrigatório Titulação

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários

**Dados:**
* Nome: José da Silva
* CPF: 111.222.333-44
* E-mail: jose@gmail.com
* Senha: 12345678
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Null
...

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios menos o campo Titulação | Os dados são preenchidos no sistema | 
| 2 | Usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o erro: "Todos os campos obrigatórios devem ser preenchidos" e fica na página