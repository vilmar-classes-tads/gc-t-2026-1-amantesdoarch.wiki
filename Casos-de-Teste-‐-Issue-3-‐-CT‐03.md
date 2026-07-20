**ID:** CT-02

**Título:** Tentativa de adicionar membro sem preencher o nome

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário deve estar logado e na tela de gerenciamento de Equipe / Planos de Trabalho.
* A equipe já deve possuir 4 planos de trabalho cadastrados

**Dados (5º Cadastro):**
* **Nome:** 
* **CPF:** 111.222.333-44
* **Função:** Bolsista
* **CH (Carga Horária):** 20h

## Passos de Execução

| Passo | Ação/Passos | Resultado Esperado |
|---|---|---|
| 1 | Usuário preenche todos os dados para um novo plano de trabalho/membro (Nome, CPF, Função, CH) | Os dados são preenchidos nos respectivos campos do formulário |
| 2 | Usuário clica no botão de "Adicionar" ou "Salvar" | O sistema exibe uma mensagem informando que está faltando preencher o campo "nome"|