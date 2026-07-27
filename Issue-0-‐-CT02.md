**ID:** CT-02

**Título:** Cadastro com sucesso preenchendo todos os campos (obrigatórios e opcionais)

**Pré-condições:** 
* O sistema deve estar acessível
* O usuário deve estar na tela de cadastro de usuários
* O CPF e o E-mail informados não devem existir no banco de dados

**Dados:**
* Nome Completo: Maria Oliveira
* Nome Social: Maria
* CPF: 111.222.333-44
* E-mail Institucional: maria@recife.ifpe.edu.br
* Senha: senha123
* Campus: Recife
* Área de Formação: Edificações
* Titulação: Mestrado
* Sexo: Feminino
* Link do Lattes: http://lattes.cnpq.br/1234567890
* Telefone: (81) 99999-9999

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário preenche todos os dados obrigatórios e opcionais corretamente | Os dados são preenchidos no sistema |
| 2 | Usuário clica no botão cadastrar | O sistema valida as informações e realiza o cadastro. O usuário é redirecionado para a tela de login com a mensagem "Cadastro realizado com sucesso". No banco de dados, a senha é salva em formato Hash e os perfis `ROLE_COORDENADOR` e `ROLE_AVALIADOR` são atribuídos ao usuário. |