# CHANGELOG.md

## [1.0.0-fase15] — 2026-12-16

### Fase 15 — Testes, Revisão Geral e Consolidação
- Revisão completa de rotas, navegação, sidebar, cabeçalho, formulários, tabelas, filtros, paginação, modais, validações, responsividade, acessibilidade e estados (carregamento, vazio, erro e sucesso).
- Configuração de `maxWorkers: 4` em `vitest.config.mts` para execução estável da suíte completa via `npm test`.
- Criação de `src/services/__tests__/phase15-consolidation.test.ts` validando integridade das 18 rotas, datasets demonstrativos, 7 perfis RBAC e 7 conectores de integração.
- Consolidação final da documentação (`README.md`, `ARCHITECTURE.md`, `CHANGELOG.md`, `HBOSS_PROGRESS.md`).

## [0.14.0-fase14] — 2026-12-16

### Fase 14 — Integrações e Backend
- Expansão de `src/api/client.ts` com cabeçalhos padronizados de autenticação/RBAC (`buildAuthHeaders`) e normalização segura de erros (`normalizeApiError`).
- Criação de `src/types/integrations.ts`, `src/api/integrations-registry.ts` e `src/services/integrations-service.ts` mapeando os 7 conectores (`Backend`, `PostgreSQL`, `eSocial`, `Sistemas Contábeis`, `Relógios de Ponto`, `Serviços de Documentos`, `ERP`) com estados transparentes (`demo_mode` / `unconfigured`, nunca conexões falsas).
- Documentação de variáveis de ambiente em `.env.example` e painel de estado de integrações em `/settings` (aba `Segurança & Sistema`).

## [0.13.0-fase13] — 2026-12-16

### Fase 13 — Configurações, Permissões e Segurança
- Implementação da rota `/settings` (`SettingsView`) com 5 abas: `Empresa & Unidades`, `Preferências & Parâmetros`, `Usuários`, `Perfis & Permissões` e `Segurança & Sistema`.
- Criação de `src/rules/security-rules.ts` (`evaluateAccessPolicy`, `formatSafeSecurityError`), `SettingsProvider` (`src/hooks/use-settings.tsx`), `src/validations/settings.ts` e `settings-demo.ts`.
- Matriz RBAC completa para os 7 perfis (`Administrador`, `RH`, `Departamento Pessoal`, `Financeiro`, `Gestores`, `Supervisores`, `Usuários com acesso limitado`), controle por unidade/módulo e proteção de dados pessoais, financeiros e médicos preparada para validação backend.

## [0.12.0-fase12] — 2026-12-16

### Fase 12 — Aprovações, Auditoria e Relatórios
- Implementação das rotas `/approvals` (`ApprovalsView`), `/audit` (`AuditView`) e `/reports` (`ReportsView`).
- Criação do `GovernanceProvider` (`src/hooks/use-governance.tsx`), `governance-service.ts`, `governance-rules.ts`, `src/validations/governance.ts` e `governance-demo.ts`.
- Central de aprovações com decisão (aprovar/rejeitar) mediante justificativa obrigatória e registro automático na trilha de auditoria (usuário, ação, registro, antes/depois e justificativa).
- Estrutura consolidada de relatórios cobrindo todos os 12 domínios (Funcionários, Departamentos, Unidades, Benefícios, Cestas básicas, Ponto, Férias, Afastamentos, Folha, Pagamentos, Rescisões e Auditoria).

## [0.11.0-fase11] — 2026-12-15

### Fase 11 — Rescisões
- Implementação da rota `/terminations` com 3 abas: `Processos de Rescisão`, `Simulação Demonstrativa` e `Histórico`.
- Criação de `src/api/terminations-api.ts` (contrato de cálculo demonstrativo sem fórmulas trabalhistas nos componentes visuais), `TerminationsProvider` (`src/hooks/use-terminations.tsx`), `terminations-service.ts`, `terminations-rules.ts`, `src/validations/terminations.ts` e `terminations-demo.ts`.
- Detalhamento de verbas/descontos, checklist de pendências com bloqueio de conclusão, documentos vinculados, demonstrativo TRCT simulado (`document`) e trilha histórica.

## [0.10.0-fase10] — 2026-12-15

### Fase 10 — Pagamentos
- Implementação da rota `/payments` com 3 abas: `Listagem de Pagamentos`, `Calendário Financeiro` e `Histórico`.
- Criação de `src/api/payments-api.ts` (fronteira explícita sem integração bancária real), `PaymentsProvider` (`src/hooks/use-payments.tsx`), `payments-service.ts`, `payments-rules.ts`, `src/validations/payments.ts` e `payments-demo.ts`.
- Alertas de vencimentos próximos e atrasos, aprovação demonstrativa, confirmação manual com comprovante interno (`document`) e bloqueio automático contra confirmação duplicada.

## [0.9.0-fase9] — 2026-12-15

### Fase 9 — Folha de Pagamento
- Implementação da rota `/payroll` com 4 abas: `Funcionários & Holerites`, `Pendências & Divergências`, `Comparativo Mensal` e `Histórico`.
- Criação de `src/api/payroll-api.ts` (fronteira para motor de cálculo backend), `PayrollProvider` (`src/hooks/use-payroll.tsx`), `payroll-service.ts`, `payroll-rules.ts` e `payroll-demo.ts`.
- Implementação de bloqueio automático de fechamento enquanto houver pendências obrigatórias em aberto, além de modais de memória de cálculo e holerite demonstrativo.

## [0.8.0-fase8] — 2026-12-15
- Férias (`/vacations`) e Afastamentos/Atestados (`/leaves`) com sigilo médico por perfil.

## [0.7.0-fase7] — 2026-12-15
- Controle de Ponto (`/time-tracking`), espelho, inconsistências e importação demonstrativa.

## [0.6.0-fase6] — 2026-12-12
- Benefícios (`/benefits`) e Cestas Básicas (`/baskets`).

## [0.5.0-fase5] — 2026-12-10
- Estrutura Organizacional (`/organization`).

## [0.4.0-fase4] — 2026-12-08
- Funcionários (`/employees`), cadastro em 12 seções e perfil individual com 10 abas.

## [0.3.0-fase3] — 2026-12-02
- Dashboard Gerencial (`/dashboard`).

## [0.2.0-fase2] — 2026-12-01
- Login (`/login`), `AdminShell`, sidebar recolhível e navegação completa.

## [0.1.0-fase1] — 2026-11-26
- Fundação Next.js, identidade visual SVG e Design System com 18 componentes.

## [0.0.1-fase0] — 2026-11-26
- Inspeção, diagnóstico e criação de `HBOSS_PROGRESS.md`.
