**ID:** CT-08

**Título:** Tentativa de cadastro faltando o campo obrigatório Senha

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários

**Dados:**
* Nome: José da Silva
* CPF: 111.222.333-44
* E-mail: jose@gmail.com
* Senha: Null
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado
...

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios menos o campo Senha | Os dados são preenchidos no sistema | 
| 2 | Usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o erro: "Todos os campos obrigatórios devem ser preenchidos" e fica na página