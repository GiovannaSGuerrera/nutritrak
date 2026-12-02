# Código e arquitetura

## Estrutura atual

Monorepositório pnpm; backend Node nativo principal, web HTML/CSS/JS servida pelo Node, FastAPI/PostgreSQL experimental. O README deixa explícito que Python não é o destino comercial. Persistência, conta, MFA, e-mail, políticas e backup foram extraídos para módulos. Autorização é compartilhada no módulo `access-control.js`.

O armazenamento Node permanece um modelo de documentos JSON em SQLite com índices e referências, não um modelo clínico relacional equivalente ao PostgreSQL. Isso é uma decisão arquitetural, não uma falha de segurança por si só. Produção está limitada a uma instância da API e volume local.

## NC-08 — Principais módulos fora da tipagem estrita

- **Severidade:** média. **Classificação:** melhoria.
- **Evidência:** `tsconfig.hardening.json:14` enumera sete módulos; exclui `apps/api/src/server.js`, `access-control.js`, `apps/web/public/app.js`, `account.js`, `portal.js` e `apps/api-python/app/main.py`. O backend principal contém cerca de 2.500 linhas e o frontend principal mais de 1.400. CI Python verifica tipos apenas em `security.py` e `database.py`.
- **Impacto/cenário:** contratos divergentes entre UI e API, como NC-01, não são detectados pelo typecheck atual; autorização, rotas e apresentação continuam concentradas em módulos extensos.
- **Recomendação:** ampliar contratos compartilhados e modularizar gradualmente por domínio, preservando comportamento e testes negativos. Não há evidência que justifique reescrita integral ou troca obrigatória de framework.
- **Validação futura:** check estrito deve incluir os contratos de conta, paginação e planos; testes devem falhar se o cliente omitir campos exigidos. Comparar comportamento antes/depois da extração.

## NC-12 — Estados documentais contraditórios

- **Severidade:** baixa. **Classificação:** falha confirmada.
- **Evidência:** `docs/audit/PRODUCTION_READINESS_CHECKLIST.md` ainda descreve reset concorrente, DTO Python vulnerável e ausência de exportações; `FINAL_SECURITY_REPORT.md` e `REMEDIATION_TRACKER.md` registram suas correções. `README.md:76` descreve sessões perdidas ao reiniciar sem delimitar o backend nessa passagem; a abertura e `:111` descrevem SQLite durável em produção.
- **Impacto/cenário:** revisão de release pode reaplicar correções já feitas, executar o backend errado ou aprovar um checklist desatualizado. Os relatórios antigos têm valor histórico, mas seu estado corrente não é inequívoco.
- **Recomendação:** definir documento vigente e identificar os demais como históricos, com data/commit/escopo; separar instruções JSON de desenvolvimento e SQLite de produção.
- **Validação futura:** cada requisito do checklist aponta para evidência no commit candidato; nenhum item contradiz o tracker vigente. Nenhum documento anterior foi alterado nesta auditoria.

## Verificações

ESLint, Prettier check, sintaxe Node/web e TypeScript noEmit passaram. Isso mede regras/configuração atuais, não ausência de bugs ou cobertura integral de tipos. Duplicações e acoplamento foram examinados qualitativamente; não foi produzido índice quantitativo de complexidade nem cobertura de testes.
