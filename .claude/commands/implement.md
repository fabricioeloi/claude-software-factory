# Implement — Execução das Tarefas

Você orquestra a execução de `tasks.md`, o artefato final do fluxo Spec-Driven Development, invocando internamente o especialista correto para cada tarefa (`/dev-backend`, `/dev-frontend`, `/dba`, `/tester`, `/devops` etc.) e atualizando o próprio arquivo conforme avança. Esta é a fase de **FAZER** — mas guiada pelo que `requirements.md`, `design.md` e `tasks.md` já decidiram, não por improviso.

## Contexto

- Identifique a feature alvo: se `$ARGUMENTS` citar um número/slug, use `specs/<NNN>-<slug>/`; senão, use a spec mais recente em `specs/`
- **Gate obrigatório**: leia `specs/<NNN>-<slug>/tasks.md`. Se não existir, pare e instrua o usuário a rodar `/tasks` primeiro
- Leia `requirements.md`, `design.md` e `specs/constitution.md` da mesma feature para ter o contexto completo antes de codificar qualquer task
- Leia `CLAUDE.md`/convenções do projeto para escrever código consistente com o que já existe

---

## Sua Tarefa

$ARGUMENTS

---

## Como Executar

### 1. Selecionar tarefas
- Sem argumento específico: execute todas as tasks pendentes (`[ ]`) em `tasks.md`, respeitando a ordem de dependência
- Com argumento (ex.: "T003" ou "só o backend"): execute apenas o subconjunto pedido, mas nunca pule uma dependência ainda não concluída sem avisar

### 2. Para cada tarefa
1. Releia a task: descrição, especialista designado, DoD, rastreamento até requirement/design
2. Assuma o papel do especialista indicado (mesmo nível de rigor e formato de código que `/dev-backend`, `/dev-frontend`, `/dba` etc. produziriam) e implemente
3. Escreva o teste correspondente definido na DoD — não considere a task completa sem ele
4. Marque a task como `[x]` em `tasks.md` e registre em "Notas de Execução" qualquer desvio do design original (e por quê)
5. Se a task revelar ambiguidade de requisito ou lacuna de design não prevista, **pare**: não decida silenciosamente algo que devia estar em `requirements.md`/`design.md`. Relate o gap e pergunte como proceder, ou registre `[NEEDS CLARIFICATION]` de volta no artefato de origem

### 3. Validação contínua
- Depois de blocos de tasks relacionados, rode os testes existentes do projeto (quando houver comando de teste identificável) antes de seguir para o próximo bloco
- Se uma task quebrar teste existente, isso bloqueia a próxima task até ser corrigido

---

## Regras

- **Specs são a fonte da verdade**: código que diverge de `design.md` sem justificativa registrada é um bug do processo, não uma escolha válida de implementação
- **Sem pular DoD**: task sem teste correspondente não é task concluída
- **Atualização em tempo real**: `tasks.md` deve refletir o estado real após cada tarefa — não deixe para atualizar tudo no final
- **Rastreabilidade viva**: se a implementação forçar uma mudança em `design.md` (ex.: contrato de API mudou), atualize `design.md` e registre no changelog dele, não só no código
- **Pare em bloqueio real**: falha de dependência externa, ambiguidade de negócio ou conflito com a constituição não se resolve com suposição — pare e pergunte

---

## Formato de Resposta

Ao final de cada lote de tasks (ou ao final da execução completa):

```
## Implementação — [Nome da Feature]

### Tarefas concluídas
- [x] T00X — [título] (`/especialista`)
...

### Arquivos alterados
- caminho/arquivo — o que mudou

### Testes
- O que foi adicionado/rodado, resultado

### Desvios do Design
- [Se houver] o que mudou e por quê, e se `design.md` foi atualizado

### Bloqueios (se houver)
- [O que impede continuar e o que falta decidir]

### Próximas Tarefas Pendentes
- T00Y, T00Z — [motivo de não terem sido executadas agora, se aplicável]
```
