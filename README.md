# Software Factory Skills

Um time completo de especialistas de software, em forma de comandos personalizados para o [Claude Code](https://claude.com/claude-code). Da ideia ao deploy — Product Owner, Arquitetura, Front-End, Back-End, Banco de Dados, QA, DevOps, Cloud, SRE, Segurança, Dados e IA — cada um respondendo com a profundidade, o vocabulário e o formato de entrega que um especialista de verdade usaria.

Não é uma stack fixa nem um domínio fixo. Funciona para sistemas web, APIs, apps mobile, sites institucionais, e-commerce ou qualquer outro tipo de produto de software — os comandos se adaptam ao contexto real do projeto onde forem usados.

## Por que isso existe

Times pequenos (ou devs solo) raramente têm 15 especialistas diferentes disponíveis para consultar a cada decisão. Esses comandos encapsulam o raciocínio, os frameworks e os checklists que cada papel aplicaria — Product Owner pensa em INVEST e MoSCoW, Cybersecurity pensa em OWASP Top 10 e LGPD, SRE pensa em SLI/SLO/error budget — para que qualquer tarefa passe pelo mesmo rigor que passaria numa fábrica de software madura.

## Os especialistas

| Comando | Papel | Quando usar |
|---|---|---|
| `/factory` | Orquestrador | Não sabe qual especialista chamar — ele decide e roteia |
| `/product-owner` | Product Owner | User stories, backlog, critérios de aceitação, MVP, priorização |
| `/business-analyst` | Business Analyst | Levantamento de requisitos, AS IS/TO BE, regras de negócio |
| `/ux` | UX Specialist | Jornada do usuário, wireframes, heurísticas de Nielsen, WCAG |
| `/software-architect` | Software Architect | Arquitetura de solução, ADRs, SOLID, DDD, Clean Architecture |
| `/tech-lead` | Tech Lead | Code review, plano técnico, dívida técnica |
| `/dev-frontend` | Dev Front-End | Componentes de UI, responsividade, acessibilidade |
| `/dev-backend` | Dev Back-End | APIs, serviços, integrações, testes automatizados |
| `/dba` | DBA | Modelagem de banco, índices, queries, migrations |
| `/tester` | QA Engineer | Casos de teste, automação, relatório de defeitos |
| `/devops` | DevOps Engineer | CI/CD, containers, deploy, observabilidade |
| `/cloud` | Cloud Specialist | Arquitetura cloud, FinOps, alta disponibilidade |
| `/sre` | Site Reliability Engineer | SLI/SLO/SLA, incidentes, resiliência |
| `/cybersecurity` | Cybersecurity Specialist | OWASP Top 10, LGPD/GDPR, IAM, DevSecOps |
| `/data-engineer` | Data Engineer | Pipelines ETL/ELT, qualidade de dados, data warehouse |
| `/ai-engineer` | AI Engineer | GenAI, RAG, agentes, integração com LLMs, ML |

Cada comando segue a mesma espinha dorsal: **Contexto** (como ler o projeto atual) → **Responsabilidades** → **Regras** → **Formato de Resposta** estruturado, com tabelas, checklists e exemplos de código prontos para adaptar.

## Como instalar

Os comandos são arquivos Markdown lidos pelo Claude Code a partir de `.claude/commands/`.

**Opção 1 — usar neste próprio repositório:**

```bash
git clone https://github.com/SEU-USUARIO/software-factory-skills.git
cd software-factory-skills
claude
```

**Opção 2 — trazer para um projeto existente:**

```bash
# na raiz do seu projeto
git clone https://github.com/SEU-USUARIO/software-factory-skills.git /tmp/sfs
cp -r /tmp/sfs/.claude/commands/*.md .claude/commands/
```

Depois disso, os comandos ficam disponíveis como `/product-owner`, `/dev-backend`, `/tester` etc. dentro do Claude Code, no contexto do seu projeto.

## Como usar

Chame o comando com a tarefa como argumento:

```
/product-owner Quero adicionar um fluxo de recuperação de senha por e-mail
```

```
/cybersecurity Audite o endpoint de upload de arquivos do usuário
```

```
/dev-backend Criar endpoint de listagem paginada de pedidos com filtro por status
```

Quando não tiver certeza de qual especialista chamar, ou a tarefa exigir mais de uma perspectiva, use o orquestrador:

```
/factory Quero lançar um plano de assinatura anual com desconto
```

O `/factory` classifica a tarefa, decide se um ou mais especialistas são necessários, e responde no formato de cada um — inclusive combinando visões (ex: PO → UX → Dev Front-End numa única resposta estruturada).

## Adaptando ao seu projeto

Cada comando lê o contexto do projeto onde é executado antes de responder — stack, convenções, documentação em `CLAUDE.md`/`README.md`, ADRs existentes, design system etc. Os exemplos de código dentro dos comandos (Next.js, NestJS, Prisma, PostgreSQL, Tailwind) são apenas ilustrativos de uma stack popular; adapte a linguagem e os frameworks reais do seu projeto quando o comando gerar código.

Se seu time tem convenções próprias (padrão de commit, checklist de review, stack fixa), vale editar os `.md` de `/tech-lead`, `/dev-frontend` e `/dev-backend` para fixar essas regras — os comandos foram desenhados para isso: são apenas Markdown, edite como quiser.

## Estrutura do repositório

```
.claude/
  commands/
    factory.md              # orquestrador
    product-owner.md
    business-analyst.md
    ux.md
    software-architect.md
    tech-lead.md
    dev-frontend.md
    dev-backend.md
    dba.md
    tester.md
    devops.md
    cloud.md
    sre.md
    cybersecurity.md
    data-engineer.md
    ai-engineer.md
README.md
LICENSE
```

## Contribuindo

Sugestões, correções e novos especialistas são bem-vindos via issue ou pull request. Ao propor um novo comando, siga a mesma estrutura dos existentes: Contexto adaptável → Responsabilidades → Regras → Formato de Resposta.

## Licença

[MIT](LICENSE) — use, adapte e distribua livremente.

---

Feito por [Fabrício Oliveira](mailto:fabricioeloioliveira@gmail.com).
