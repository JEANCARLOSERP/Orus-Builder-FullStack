# 🤖 ORUS Builder – Instruções para Agentes AI (Coding Assistants)

Estas diretrizes tornam um agente imediatamente produtivo neste monorepo (workspaces `frontend` e `backend`). Foque em seguir padrões existentes – nada aspiracional.

## 1. Visão Geral Essencial
Backend (Express + TypeScript) inicializa **15 engines** em `backend/src/server.ts` (sequência rígida). Cada engine expõe métodos `initialize()` + `start()` e registra capacidades (ex.: `cigProtocolEngine`, `cognitiveGenerationEngine`, `promptEngine`). Frontend (React + Vite) consome endpoints de geração e status. Banco atual é mock (`mock-database`); persistência real ainda não integrada – não introduza queries externas sem migrar camada de DB.

## 2. Arquitetura & Fluxo de Geração
Fluxo principal Prompt → Pipeline (6 estágios) → Código:
1. `stagePrepare` (análise, escopo, templates)
2. `stageGenerate` (IA via `AIProviderFactory`)
3. `stageSpecialize` (componentização)
4. `stageValidate` (AST + TS checks)
5. `stageOptimize` (performance, limpeza)
6. `stageQualityAnalysis` (métricas, segurança, acessibilidade)
Orquestrador: `orchestrationEngine` coordena fallback, cache e métricas.

## 3. Endpoints Críticos (Backend)
- Health: `GET /health` (status de todos engines) / `GET /api/engines/status`
- Prompt geração direta: `POST /api/generate`
- Geração validada (cognitive engine): `POST /api/v1/generation/generate`
- Modo job (async): `POST /api/v1/generation` + `GET /api/v1/generation/:jobId/status|result|download`
- Test helpers: `/api/test/*` (testing, deployment, monitoring, collaboration, security, marketplace)
- Trinity check: `GET /api/v1/trinity/health`
Evite criar novos estilos de URL; siga o prefixo `/api/v1/<domínio>` para recursos versionados.

## 4. Convenções de Código
- Arquivos de engine: `<nome>-engine.ts` em `backend/src/engines/`.
- Controllers: `<feature>.controller.ts` em `backend/src/controllers/` (métodos públicos, bind explícito em rotas).
- Rotas consolidadas em `backend/src/server.ts` ou em `routes/*.routes.ts` (ex.: `generation.routes.ts`).
- Blueprint pipeline: arquivos em `backend/src/blueprint/` usam enums e tipos locais + padrão Singleton (`getInstance()`), logging via `logger` e progress tracking (`parseProgress`).
- Tipos compartilhados: `shared/types` + `backend/src/core/types/*` (não duplicar interfaces; estender se necessário).
- Logging: utilize `logger.info|error|debug` (não inserir `console.log` em código de engine novo).

## 5. Padrão de Inicialização de Engine (Exemplo)
```
await myNewEngine.initialize({ enabled: true, ...options });
await myNewEngine.start();
activeEngines.push('MyNew');
console.log('  ✅ Engine X/15: MyNew');
```
Mantenha a ordem sem quebrar a contagem e atualize o bloco final de resumo se adicionar/retirar engines.

## 6. Workflow Dev & Comandos
Windows (cmd):
```
REM Iniciar backend
cd backend && npm run dev
REM Iniciar frontend
cd ..\frontend && npm run dev
REM Build monorepo
cd .. && npm run build
REM Lint ambos
npm run lint
REM Testes backend
cd backend && npm test
REM Testes frontend
cd ..\frontend && npm test
```
Workspaces root: scripts agregam via `--workspace=<nome>`. Não inventar novos scripts sem atualizar `package.json` raiz.

## 7. Testes & Validação
Backend usa Jest (`test`, `test:watch`, `test:coverage`). Frontend usa Vitest (`test`, `test:coverage`). Para novo módulo backend: crie teste unitário em `backend/__tests__/` ou padrão de projeto se presente (não há pasta listada – confirmar antes de criar). Não escreva testes E2E arbitrários; seguir formato de retorno usado pelos endpoints de geração (campos: `success`, `generationId`, `files`, `metadata`).

## 8. Geração de Código – Boas Práticas
- Prefira rota validada (`/api/v1/generation/generate`) ao invés de `/api/generate` para garantir pipeline completo.
- Ao extender pipeline, preserve métricas (`generationTime`, `totalFiles`, `confidence`, `cigScore`).
- Ao adicionar arquivo gerado, manter estrutura `{ path, fileName, content, language, type, lines }`.

## 9. Blueprint Parsing
Uso típico: `blueprintParser.uploadBlueprint(...)` dispara parsing assíncrono (status em `parseStatus`). Ao adicionar novos marcadores, centralizar regex em `ORUS_PATTERNS`. Evitar lógica de parsing espalhada em outros módulos.

## 10. Erros & Pitfalls
- Missing `GROQ_API_KEY` → `aiProvider` pode retornar vazio; tratar fallback antes de falhar.
- Mock DB: estados não persistem entre reinícios; não assumir integridade transacional.
- Geração "direct" bypassa validação CIG; não usar para fluxos críticos.
- Não renomear rotas existentes sem atualizar frontend consumidor.

## 11. Extensões Comuns
- Novo endpoint: seguir padrão `this.app.<verbo>('/api/v1/<domínio>/<ação>', controller.<método>.bind(controller))`.
- Novo engine: garantir métodos `initialize(config)` + `start()` + `getStatus()` e inserir health no endpoint `/health` (map `enginesStatus`).
- Novo scanner/validador: anexar na fase correta do pipeline (ex.: qualidade → `stageQualityAnalysis`).

## 12. Checklist Antes de Commit
- [ ] Tipagem sem `any` desnecessário
- [ ] Nenhum `console.log` residual (usar logger)
- [ ] Scripts não alterados sem necessidade
- [ ] Rotas seguem prefixo `/api/v1/`
- [ ] Campos esperados nos retornos (`success`, IDs, métricas)
- [ ] Não duplicou tipos já existentes em `core/types` ou `shared/types`

## 13. Quando Pedir Mais Contexto
Se faltar: modelo de dados real (DB), padrões de cache, política de autenticação real além de mock, ou convenções de testes de integração – solicitar ao maintainer antes de prosseguir.

---
Feedback bem-vindo: quais seções precisam de mais detalhe (ex.: pipeline, segurança, testes)? Indique que partes estão ambíguas e posso refinar rapidamente.

## 14. Orquestração & Fallback
- Fluxo começa em `orchestrationEngine.executeWorkflow()` ou endpoint `/api/v1/generation/generate` → pipeline de 6 estágios.
- Fallback: se falha antes de `stageValidate`, tenta regenerar prompt reduzindo complexidade (1 retry) e aborta se persistir.
- Não adicionar retries locais adicionais; usar `maxRetries` definido em `initializeEngines()`.
- Cache somente se `enableCaching` ativo (hoje desativado); chave recomendada: `hash(prompt|framework|language)`.

## 15. Troubleshooting Rápido
- Resposta sem arquivos: checar chave `GROQ_API_KEY`; retornar erro claro se ausente.
- Engine ausente em `/health`: validar chamada de `initialize()` + `start()` e implementação de `getStatus()`.
- 404 em rota nova: confirmar montagem antes de `start()` e prefixo `/api/v1/` consistente.
- Geração > 20s: inspecionar tempos retornados (`generationTime`); reduzir `temperature` ou tokens do provider.
- Código sem tipos: garantir propagação de `language='typescript'` até `stageGenerate`.

## 16. Adicionar Novo Engine
1. Criar `backend/src/engines/<nome>-engine.ts` (singleton ou instância).
2. Implementar `initialize(config)`, `start()`, `getStatus()` retornando `'running'`.
3. Inserir sequência em `initializeEngines()` mantendo contagem (atual 15 → 16).
4. Atualizar map em `/health` e `/api/engines/status`.
5. Usar `logger` internamente (evitar `console.log` exceto bloco de resumo em `server.ts`).
6. Expor rotas novas com padrão `/api/v1/<dominio>/<acao>`.

## 17. Prompt – Exemplo
Bom:
```
Criar componente de tabela responsiva com paginação (20 itens/página), ordenação por 3 colunas, busca por texto, modo dark e acessibilidade ARIA. Usar React + TypeScript + Tailwind.
```
Ruim:
```
Faz uma tabela legal
```
Regra: declarar função, interações, limites, tecnologias e requisitos (acessibilidade/performance).

## 18. Comandos de Verificação
```
REM Health geral
curl http://localhost:5000/health
REM Status engines detalhado
curl http://localhost:5000/api/engines/status
REM Geração validada
curl -X POST http://localhost:5000/api/v1/generation/generate -H "Content-Type: application/json" -d "{\"prompt\":\"Criar dashboard com 4 cards e gráfico de linhas\"}"
REM Teste CIG
curl -X POST http://localhost:5000/test/cig -H "Content-Type: application/json" -d "{\"code\":\"export const X=1\"}"
```

---
Se quiser posso condensar mais ou expandir (ex.: detalhar métricas de qualidade ou adicionar formato de retorno de cada estágio). Indique o próximo ajuste.
