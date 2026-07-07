# lab-guidelines

Normas, templates e processo de onboarding técnico do IARA++ no GitHub.

## Se você acabou de entrar no lab

1. Peça acesso à organização `iara-ufabc` (peça ao coordenador ou a um admin do time).
2. Leia este documento inteiro — é curto.
3. Antes de criar um repositório, confira se seu caso já é coberto por um repo existente (`shared-tools`, `lab-infra`, etc).
4. Para criar um projeto novo, abra uma issue neste repositório usando o template **"Solicitar novo repositório"**.
5. Depois que o repositório for criado, copie a estrutura de [`repo-template`](../repo-template) e preencha o README.

## Convenção de nomes de repositório

```
[linha-de-pesquisa]-[nome-curto-do-projeto]
```

Exemplos: `odometria-rocket-tank`, `visao-aruco-groundtruth`, `edge-ai-capacete-inteligente`

Linhas de pesquisa usadas no lab: `robotica`, `edge-ai`, `visao-computacional`, `sistemas-ciberfisicos`, `iot`.

## Topics obrigatórios em todo repositório

Toda vez que um repositório for criado, adicione pelo menos 3 topics (aba "About" → engrenagem → Topics):

- **Linha de pesquisa**: `robotica`, `edge-ai`, `visao-computacional`, etc.
- **Tipo**: `iniciacao-cientifica`, `tcc`, `mestrado`, `doutorado`, `extensao`
- **Status**: `ativo`, `concluido`, `arquivado`

Isso permite filtrar todos os repositórios da organização por tema/status sem abrir cada um.

## Ciclo de vida de um repositório

- **Ativo**: commits recentes, aluno responsável presente no lab.
- **Concluído**: projeto entregue (TCC defendido, artigo publicado). Mantém o topic `concluido`, mas não precisa de manutenção ativa.
- **Arquivado**: sem atividade há mais de 6 meses e sem responsável ativo no lab. Use "Archive repository" nas configurações do GitHub (fica somente leitura, não é excluído) e mova a linha para a tabela de "Projetos arquivados" no README da organização.

Quando um aluno se forma ou sai do lab, o repositório **permanece na organização** (nunca em conta pessoal) e a responsabilidade de manutenção passa para o orientador ou para quem assumir a linha de pesquisa.

## Permissões

O lab usa GitHub Teams para gerenciar acesso:

- **admins** — coordenador + responsáveis técnicos pela organização
- **members** — todos os alunos ativos do lab (acesso de escrita nos repos em que participam)
- **alumni** — ex-alunos (acesso de leitura, mantém histórico visível)

Não é necessário pedir acesso repositório por repositório — a entrada no time `members` já cobre o padrão.

## Templates disponíveis

- [`repo-template`](../repo-template) — estrutura padrão para novos projetos (README, .gitignore, LICENSE)
- Issue template "Solicitar novo repositório" — usado para pedir a criação de um repo
