<html><head></head><body><p><strong>ID:</strong> CT-01</p>
<p><strong>Título:</strong> Tentativa de cadastro faltando o campo obrigatório CPF</p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>O sistema deve estar acessível</li>
<li>O usuário deve estar na tela de cadastro de usuários</li>
</ul>
<p><strong>Dados:</strong></p>
<ul>
<li>Nome: José da Silva</li>
<li>CPF: Null</li>
<li>E-mail: jose@gmail.com</li>
<li>Senha: 12345678</li>
<li>Campus: Recife</li>
<li>Área de Formação: Ciência da Computação</li>
<li>Titulação: Doutorado</li>
</ul>

Passo | Ação/Passos | Resultado Esperado
-- | -- | --
1 | Usuário preenche todos os dados obrigatórios menos o campo CPF | Os dados são preenchidos no sistema
2 | Usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o erro: "Campos obrigatórios não preenchidos" e fica na página

</body></html>