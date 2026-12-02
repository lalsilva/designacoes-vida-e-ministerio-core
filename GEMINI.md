# GEMINI.md — `@lalsilva/designacoes-vida-e-ministerio-core`

Biblioteca de domínio (`v1.0.0`, pacote NPM privado no GitHub Packages) que atua como fonte única de verdade (tipos, validadores S-38 e motor de sugestão) para a API e o Frontend do Sistema de Designações JW.

## Arquitetura & Restrições
- **Stack:** TypeScript (`tsc` gerando `.js`, `.d.ts` e `.map` em `dist/`) + Vitest (`*.spec.ts` em *co-location*, excluídos do build). Sem ESLint/Prettier configurados.
- **Zero dependências de runtime:** Manter apenas funções puras e determinísticas, sem I/O e sem mutar arrays ou objetos recebidos como entrada.
- **Módulos:**
  - `src/index.ts`: **Barrel file puro** (apenas `export *`). Nunca declarar tipos ou lógica aqui para evitar dependências circulares em runtime com `enum`.
  - `src/types/index.ts`: Fonte única de todos os `enum` e `interface` (leia este arquivo antes de propor novos contratos).
  - `src/validators/eligibility.ts`: Elegibilidade de titular e ajudante (S-38).
  - `src/validators/schedule.ts`: Disponibilidade de calendário e conflitos de agenda.
  - `src/suggesters/assignment.ts`: Filtragem e ranqueamento de candidatos.

## Invariantes de Domínio
- **Erros para i18n:** Nunca retornar mensagens de erro hardcoded; usar exclusivamente `ValidationReasonCode`.
- **Hierarquia de privilégios:** `Publisher` (1) < `MinisterialServant` (2) < `Elder` (3).
- **Elegibilidade:**
  - Titular: seção `Ministry` exige `isActiveStudent === true`; respeitar `requiredGender` (exceto `'ANY'`) e `minimumPrivilege`.
  - Ajudante: exige `requiresAssistant === true` e `assignee.id !== assistant.id`. Mesmo gênero sempre permitido; gênero oposto apenas se `allowsFamilyAssistant === true` e ambos tiverem o mesmo `familyGroupId` preenchido.
- **Calendário e Conflitos (sempre em UTC):**
  - `cancelsMidweekMeeting === true` cancela toda a **semana de serviço (segunda a domingo)**. Eventos com `false` mantêm a reunião válida.
  - Ignorar designações com status `Canceled` ou `Substituted` em conflitos e histórico.
  - Mesmo dia UTC: bloqueia se o publicador já for titular **ou** ajudante.
  - Mesmo mês/ano UTC: bloqueia se já for **titular** do mesmo `partId` (ajudantes não têm trava mensal).
- **Motor de Sugestão:**
  - Semana cancelada retorna `[]` imediatamente.
  - Histórico considera apenas designações ativas estritamente anteriores à data-alvo (excluindo o mesmo dia UTC).
  - `suggestAssignees` ordena por: `matchesTargetPrivilege` (`true` primeiro) → `lastPartAssignmentDate` asc (`null` primeiro) → `lastAnyAssignmentDate` asc (`null` primeiro) → `fullName` (`localeCompare`).
  - `suggestAssistants` ordena por: `lastAssistantAssignmentDate` asc (`null` primeiro) → `lastAnyAssignmentDate` asc (`null` primeiro) → `fullName` (`localeCompare`).

### Campos Passivos em `IPublisher` (Contrato Compartilhado — `v1.0.0`)
Os validadores e o motor de sugestão consomem exclusivamente `id`, `fullName`, `gender`, `privilege`, `familyGroupId` e `isActiveStudent`. Os demais campos pertencem ao contrato público da `v1.0.0` (DTO compartilhado entre API e Frontend) sem regra ativa nesta versão:
- **Aprovações específicas e qualificação básica (`v1.1.0+`):** `isApprovedChairman`, `isApprovedCbsConductor`, `canPray`, `canReadCbs`, `isBaptized` (hoje usados para persistência/filtros no consumidor; futuras validações em `validateAssigneeEligibility`).
- **Contexto demográfico, familiar e administrativo:** `maritalStatus`, `isParent`, `isMinor`, `specialAssignment` (exibição de perfil e apoio à decisão humana na escala; possíveis regras opcionais/equilíbrio de carga no futuro).

**Diretrizes obrigatórias para o agente sobre esses campos:**
1. **Não remover, renomear nem tornar opcionais** esses campos por estarem sem uso direto nos validadores.
2. **Não inferir nem adicionar validações implícitas** para eles sem solicitação explícita.
3. **Nunca fazer matching por string em `IMeetingPart.name`** para acionar flags como `canPray` ou `isApprovedChairman`. Quando essas regras forem implementadas no futuro, estender `IMeetingPart` com um discriminador tipado explícito e adicionar os novos códigos em `ValidationReasonCode`, acompanhados de testes unitários no Vitest.

## Empacotamento, Versionamento & Gitflow
- **SemVer:** Pacote já publicado (`v1.0.0`). Alertar explicitamente se qualquer mudança introduzir *breaking change* em tipos, enums ou assinaturas exportadas.
- **Empacotamento:** `package-lock.json` permanece no `.gitignore`; publicação ocorre apenas via GitHub Actions em `release: [published]` na `main`.
- **Branches:** Gitflow (`main`, `develop`, `feature/*`, `fix/*`, `refactor/*`, `docs/*`, `release/*`, `hotfix/*`). Correções pós-merge sempre em *fix forward* (nunca reescrever histórico da `develop` ou `main`).
- **Commits:** Granulares em Conventional Commits (`feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`).

## Padrões de Código & Conduta do Agente
- **Idiomas:** Conversa no chat e `README.md` em **português**; código, tipos, testes, JSDoc e commits estritamente em **inglês**.
- **Documentação:** Todo símbolo e propriedade exportada deve ter JSDoc (preservado nos `.d.ts`).
- **Verificação obrigatória:** Ao concluir alterações, rodar `npm test && npm run build` e garantir 100% de aprovação.
- **Aprovação prévia:** Apresentar um plano curto antes de editar mais de 2 arquivos; nunca executar `git push`, criar releases/tags ou alterar `.github/workflows/publish.yml` sem confirmação explícita.