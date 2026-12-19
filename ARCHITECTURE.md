# ARCHITECTURE.md — Arquitetura do Projeto HBoss

## Princípios Estruturais

1. **Separação estrita de camadas:** componentes visuais em `src/components/` nunca contêm regras trabalhistas, fórmulas de cálculo ou chamadas diretas de rede.
2. **Transparência de ambiente:** dados demonstrativos ficam centralizados em `src/demo/` e sinalizados por `EnvironmentBanner`.
3. **Preparação para backend real e PostgreSQL:** toda comunicação externa é isolada em `src/api/` e orquestrada via `src/services/`.
4. **Acessibilidade e consistência visual:** foco visível (`#3D8BE8`), rótulos explícitos e estados semânticos que combinam ícone/texto com cor.

## Organização de Pastas (`src/`)

| Diretório | Responsabilidade |
| :--- | :--- |
| `src/app/` | App Router, layout raiz, `/login`, `/dashboard`, `/employees`, `/organization`, `/benefits`, `/baskets`, `/time-tracking`, `/vacations`, `/leaves`, `/payroll`, `/payments`, `/terminations`, `/approvals`, `/audit`, `/reports`, `/settings`, `(admin)` route group, metadados e favicon |
| `src/components/ui/` | Biblioteca base do Design System (`Button`, `Input`, `Select`, `Textarea`, `Checkbox`, `Radio`, `Card`, `Modal`, `Dialog`, `Table`, `Badge`, `Alert`, `Dropdown`, `Tooltip`, `Pagination`, `Loading`, `EmptyState`, `ErrorState`) |
| `src/components/shared/` | Componentes corporativos transversais (`HBossLogo`, `EnvironmentBanner`, `PageHeader`, `Breadcrumbs`, `GlobalSearch`, `UnitSelector`, `NotificationsMenu`, `UserMenu`, `LoginForm`, `PlannedModuleView`, `DashboardView`, `EmployeesListView`, `EmployeeForm`, `EmployeeProfileView`, `OrganizationView`, `BenefitsView`, `BasketsView`, `TimeTrackingView`, `VacationsView`, `LeavesView`, `PayrollView`, `PaymentsView`, `TerminationsView`, `ApprovalsView`, `AuditView`, `ReportsView`, `SettingsView`, `DesignSystemShowcase`) |
| `src/layouts/` | Shells e containers de estrutura (`AdminShell`, `AdminSidebar`, `AdminHeader`, `FoundationShell`, `Container`) |
| `src/services/` | Camada de serviços para os módulos e indicadores |
| `src/api/` | Cliente HTTP centralizado (`client.ts`), `ApiClientError`, normalização de erros, cabeçalhos de autenticação/RBAC, registro de integrações (`integrations-registry.ts`) e contratos de fronteira (`payroll-api.ts`, `payments-api.ts`, `terminations-api.ts`) |
| `src/types/` | Interfaces e tipos TypeScript por domínio |
| `src/demo/` | Dados sintéticos centralizados para demonstração |
| `src/hooks/` | Hooks reutilizáveis de interface (`useDisclosure`) |
| `src/utils/` | Utilitários puros (`cn`, `formatCurrencyBRL`, `formatDateBR`, `maskCpf`) |
| `src/validations/` | Esquemas de validação com Zod |
| `src/rules/` | Regras de apresentação de status e preparação para RBAC |
| `src/config/` | Identidade da marca, paleta oficial, tokens e registro de rotas |

## Identidade Visual Oficial

- **Azul-marinho principal:** `#142B49`
- **Azul corporativo:** `#24558A`
- **Azul de destaque:** `#3D8BE8`
- **Fundo geral:** `#F5F7FA`
- **Superfícies:** `#FFFFFF`
- **Texto principal:** `#182638`
- **Texto secundário:** `#718096`
- **Sucesso:** `#16A37A`
- **Atenção:** `#D99A28`
- **Erro:** `#D94B50`
