# HBoss

> **"Gestão inteligente. Controle total."**  
> Plataforma empresarial de Recursos Humanos e Departamento Pessoal.

## Visão Geral

O **HBoss** está sendo desenvolvido de forma incremental em fases auditáveis e validadas, conforme o plano definido em [Spec.md.txt](./Spec.md.txt) e acompanhado em [HBOSS_PROGRESS.md](./HBOSS_PROGRESS.md).

## Stack Tecnológica

- **Framework:** Next.js (App Router) + React + TypeScript (`strict`)
- **Estilização:** Tailwind CSS v4 + Design Tokens oficiais HBoss
- **Componentes & Acessibilidade:** Primitivos Radix UI + `class-variance-authority` + `lucide-react`
- **Validação:** Zod
- **Testes:** Vitest + Testing Library (`jsdom`)

## Execução Local

```bash
# Instalar dependências
npm install

# Rodar servidor de desenvolvimento
npm run dev

# Verificação de tipos, lint, testes e build de produção
npm run typecheck
npm run lint
npm test
npm run build
```

Acesse `http://localhost:3000` após iniciar `npm run dev`.

## Estado Atual

- **Fases 0 a 15 concluídas:** plataforma completa de RH & Departamento Pessoal cobrindo Design System (`/`), Login (`/login`), Dashboard (`/dashboard`), Funcionários (`/employees`), Estrutura Organizacional (`/organization`), Benefícios (`/benefits`), Cestas Básicas (`/baskets`), Ponto (`/time-tracking`), Férias (`/vacations`), Afastamentos (`/leaves`), Folha (`/payroll`), Pagamentos (`/payments`), Rescisões (`/terminations`), Aprovações (`/approvals`), Auditoria (`/audit`), Relatórios (`/reports`) e Configurações/Permissões/Segurança (`/settings`).
- O sistema opera explicitamente em **modo demonstrativo**, sem conexão com backend real, PostgreSQL, bancos ou eSocial até o provisionamento das variáveis descritas em `.env.example`.
