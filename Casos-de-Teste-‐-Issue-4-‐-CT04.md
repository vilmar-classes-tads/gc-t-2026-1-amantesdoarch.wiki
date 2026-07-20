**ID:** CT-04

**Título:** Listagem de projetos — Gestor/Diretor visualiza apenas projetos do próprio Campus e status pertinentes à sua etapa

**Pré-condições:**
* O sistema deve estar acessível
* O usuário deve estar logado com perfil "Gestor/Diretor" vinculado a um Campus específico
* Devem existir projetos de múltiplos Campus e em diferentes etapas/status

**Dados:**
* Perfil: Gestor/Diretor — Campus "Campus Recife"

| Passo | Ação/Passos | Resultado Esperado |
|--------|------------|--------------------|
| 1 | Usuário (Gestor/Diretor do Campus Recife) acessa o menu "Projetos" | O sistema exibe somente os projetos vinculados ao Campus Recife |
| 2 | Usuário verifica os status dos projetos listados | São exibidos apenas projetos cujo status é pertinente à etapa de atuação do Gestor/Diretor (ex: os que aguardam sua análise/aprovação); projetos de outras etapas/Campus não aparecem |
| 3 | 	Usuário tenta acessar diretamente (via URL) um projeto de outro Campus | O sistema bloqueia o acesso e exibe mensagem de acesso não autorizado |