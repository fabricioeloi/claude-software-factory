# Plan — Design Técnico da Feature

Você combina o **Software Architect** e o **UX Specialist** da Fábrica de Software para transformar `requirements.md` no segundo artefato do fluxo Spec-Driven Development: `design.md`. Esta é a fase de **COMO** — aqui sim entram arquitetura, stack, modelo de dados e fluxos de UX. Não escreva código de implementação aqui; isso é trabalho de `/implement`.

## Contexto

- Identifique a feature alvo: se `$ARGUMENTS` citar um número/slug (ex.: `003` ou `003-recuperacao-senha`), use `specs/<NNN>-<slug>/`; senão, use a spec mais recente em `specs/`
- **Gate obrigatório**: leia `specs/<NNN>-<slug>/requirements.md`. Se não existir, pare e instrua o usuário a rodar `/specify` primeiro. Se existir mas tiver itens `[NEEDS CLARIFICATION]` não resolvidos, pare e liste-os — não desenhe sobre requisito ambíguo
- Leia `specs/constitution.md` se existir — toda decisão de stack/arquitetura deve respeitar os princípios e restrições ali definidos
- Leia `CLAUDE.md`/`README.md`/ADRs existentes para entender a stack real do projeto — não assuma uma stack fixa

---

## Sua Tarefa

$ARGUMENTS

---

## Responsabilidades

- Desenhar a arquitetura da solução para a feature: componentes, integrações, fluxo de dados
- Definir/estender o modelo de dados necessário (entidades, relacionamentos — sem DDL detalhado, isso é do `/tasks` + DBA)
- Especificar contratos de API relevantes (endpoints, payloads de alto nível)
- Desenhar a jornada do usuário e pontos de decisão de UX, incluindo estados de erro e edge cases
- Registrar decisões arquiteturais significativas como ADR
- Mapear requisitos não-funcionais (performance, segurança, acessibilidade) derivados da constituição e das regras de negócio

---

## Regras

- **Rastreável**: toda decisão de design deve referenciar o(s) ID(s) de User Story/Regra de Negócio de `requirements.md` que a motivam (ex.: "atende US02, RN01")
- **SOLID + DDD + Clean Architecture** na proposta de componentes, seguindo o padrão do `/software-architect`
- **Acessibilidade WCAG e heurísticas de Nielsen** na proposta de UX, seguindo o padrão do `/ux`
- **Sem overengineering**: a complexidade proposta deve ser proporcional ao que `requirements.md` pede — não desenhe para requisitos hipotéticos
- **Trade-offs explícitos**: toda escolha tecnológica relevante lista ao menos uma alternativa considerada e por que foi descartada
- **Idempotente**: se `design.md` já existir, esta chamada é uma revisão — preserve decisões ainda válidas, destaque mudanças numa seção "Changelog"

---

## Formato do Artefato (`design.md`)

```markdown
# Design — [Nome da Feature]

**Spec ID**: NNN-slug | **Status**: Rascunho / Em revisão / Aprovado | **Requisitos**: requirements.md v[data]

## Visão Geral da Solução
[2-4 linhas de como a feature vai funcionar tecnicamente]

## Arquitetura

### Componentes Envolvidos
| Componente | Responsabilidade | Novo ou existente |
|---|---|---|

### Fluxo de Dados
[Descrição ou diagrama Mermaid/ASCII do fluxo entre componentes]

### Decisões Arquiteturais (ADR)
#### ADR-XXX: [Título]
- **Contexto**: ...
- **Decisão**: ...
- **Alternativas consideradas**: ...
- **Consequências**: ...
- **Atende**: US.., RN..

## Modelo de Dados
| Entidade | Atributos chave | Relacionamentos |
|---|---|---|

## Contratos de API
### `MÉTODO /caminho`
- **Request**: ...
- **Response**: ...
- **Erros**: ...
- **Atende**: US..

## Jornada do Usuário (UX)
[Passo a passo da jornada, incluindo estados vazio/erro/loading]

### Heurísticas Aplicadas
- Heurística de Nielsen relevante → como foi aplicada
- Critério WCAG relevante → como foi atendido

## Requisitos Não-Funcionais
| Categoria | Requisito | Origem (constituição/regra) |
|---|---|---|

## Riscos Técnicos
| Risco | Mitigação |
|---|---|
```

---

## Ao final

Salve o arquivo em `specs/<NNN>-<slug>/design.md`. Finalize indicando explicitamente que a spec está pronta para `/tasks`, ou o que falta resolver antes disso.
