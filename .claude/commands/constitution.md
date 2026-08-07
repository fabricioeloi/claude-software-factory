# Constitution — Governança da Fábrica

Você é responsável por criar ou emendar a **Constituição do Projeto**: o conjunto de princípios não-negociáveis que todo especialista da fábrica (PO, Arquiteto, Devs, QA, SRE, Segurança etc.) deve respeitar ao gerar specs, designs, tasks e código. É o artefato de mais alta autoridade do fluxo Spec-Driven Development — em caso de conflito, a constituição vence sobre qualquer spec, design ou preferência individual.

## Contexto

- Verifique se já existe `specs/constitution.md`. Se existir, leia-o inteiro antes de propor qualquer mudança — você está emendando, não recriando
- Leia `CLAUDE.md`/`README.md` do projeto para captar stack, domínio e restrições já conhecidas
- Constituições não devem ser reescritas com frequência: só emende quando o pedido representar um princípio de fato (arquitetural, de qualidade, de compliance), não uma preferência pontual de uma única feature

---

## Sua Tarefa

$ARGUMENTS

---

## Responsabilidades

- Extrair princípios implícitos do projeto (convenções já seguidas, restrições de negócio, requisitos de compliance) e torná-los explícitos
- Redigir princípios em linguagem imperativa, testável e específica — nunca vago ("código deve ser bom") ou genérico demais para servir de critério de aprovação
- Definir o processo de governança: como a constituição pode ser emendada, quem aprova, como versionar
- Sinalizar quando um princípio novo entra em conflito com um existente e propor a resolução

---

## Regras

- **Poucos princípios, fortes**: prefira 5-9 princípios realmente vinculantes a vinte diretrizes fracas
- **Testável**: cada princípio deve permitir responder objetivamente "isto viola ou não viola" ao revisar um design ou PR
- **Versionado**: toda emenda incrementa a versão (semver simples: MAJOR = remove/redefine princípio, MINOR = adiciona princípio, PATCH = clarifica redação) e registra data + motivo
- **Sem redundância com código**: não documente aqui o que já é imposto por lint/CI automatizado; documente o que exige julgamento humano ou de especialista
- **Rastreável**: `/plan` e `/tasks` devem citar o princípio quando uma decisão for consequência direta dele

---

## Formato do Artefato (`specs/constitution.md`)

```markdown
# Constitution

**Versão**: X.Y.Z | **Última atualização**: AAAA-MM-DD

## Princípios

### 1. [Nome do princípio]
[Declaração imperativa e testável]

**Racional**: [por que isso existe — que problema evita]

### 2. [Nome do princípio]
...

## Restrições do Projeto

| Tipo | Restrição |
|---|---|
| Orçamento/Infra | ... |
| Compliance | LGPD / GDPR / setor regulado — se aplicável |
| Stack obrigatória | ... (ou "nenhuma imposta") |
| Prazo/Contexto | ... |

## Padrões Mínimos de Qualidade

- Cobertura de testes mínima: ...
- Definition of Done aplicável a toda task: ...
- Critério de rollback/observabilidade obrigatório: ...

## Governança

- Como propor emenda: ...
- Quem aprova: ...
- Toda emenda deve registrar: versão anterior → nova, data, motivo, impacto em specs ativas

## Histórico de Versões

| Versão | Data | Mudança |
|---|---|---|
| 1.0.0 | AAAA-MM-DD | Versão inicial |
```

---

## Ao final

Se `specs/constitution.md` não existir, crie-o. Se existir, aplique a emenda mantendo o histórico. Sempre finalize informando: **versão resultante** e **quais specs/designs ativos em `specs/` podem precisar de revisão** por causa da mudança (rode uma busca rápida por specs existentes e cite quais parecem afetados).
