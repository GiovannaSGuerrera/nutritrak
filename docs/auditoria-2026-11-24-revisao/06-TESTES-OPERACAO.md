# Testes e operação

## Checks atuais independentes

| Check | Resultado atual | Limite |
|---|---|---|
| `node scripts/check.cjs` | Exit 0 | Sintaxe Node/web, não bundle nem integração |
| `node node_modules/typescript/bin/tsc -p tsconfig.hardening.json` | Exit 0 | Sete módulos, noEmit |
| `node node_modules/eslint/bin/eslint.js apps scripts` | Exit 0 | Regras configuradas |
| Prettier `--check` nos globs de código definidos no projeto | Exit 0 | Não escreveu formatação |
| `node --test apps/api/test/access-control.test.js apps/api/test/totp.test.js` | 3 aprovados, 0 falhas | Testes lidos antes; sem filesystem/rede |
| Python `ast.parse`, via `python -B` | 14 arquivos aprovados | Sem importar aplicação/DB ou gerar pyc |
| Handler de conta com conta sintética em memória | Dois 403 confirmam NC-01 | persist/audit substituídos por funções que falhariam; nunca chamadas |
| OSV QueryBatch | 157 consultas, zero matches | Advisory por versão, não scan de imagem/OS |

As suítes completas Node, E2E, pytest, Alembic, backup e benchmark foram inspecionadas, mas não executadas: escrevem em disco/banco ou produzem relatórios fora desta pasta. Não foi iniciado servidor: loadStore cria diretório e inicializa persistência. Não foi executado nem mesmo GET contra API real: rate limiting e despacho podem gravar estado também em leitura HTTP.

## NC-06 — Homologação operacional ainda não demonstrada

- **Severidade:** alta. **Classificação:** risco potencial.
- **Evidência:** `docs/audit/MANUAL_ACTIONS_REQUIRED.md` mantém gates explícitos para CI remoto, imagens Linux, TLS/host, SMTP, backup independente/restore e alertas. `docker-compose.production.yml` e `infra/Caddyfile` descrevem uma implantação, não provam que foi operada. `server.js:2341` usa SELECT 1 para ready; isso não atesta espaço em disco, backup recente nem entrega de e-mail.
- **Impacto/cenário:** lançamento sem validar esses gates pode falhar na recuperação de acesso, disponibilidade ou recuperação de dados. Ausência de evidência local não prova que o operador não tenha controles externos.
- **Recomendação:** homologar release em ambiente segregado, registrar digests das imagens, TLS/origem/porta privada, capacidade/disco, SMTP, backup externo/restauração e alertas com responsáveis e RPO/RTO.
- **Validação futura:** evidências vinculadas ao commit/imagem; falha de relay e backup gera alerta acionável; restore isolado atende RPO/RTO e invalida sessões/links; teste de acesso direto ao backend confirma topologia de proxy.

## NC-07 — Privacidade operacional e retenção sem evidência final

- **Severidade:** alta. **Classificação:** risco potencial.
- **Evidência:** `legal/README.md:1` exige documentos aprovados; somente README foi identificado nessa pasta. `account-security.js` registra privacyRequests e bloqueia exclusão automática com vínculos; não implementa, por si só, atendimento humano/retensão clínica. `MANUAL_ACTIONS_REQUIRED.md` mantém o gate de políticas/retensão aberto.
- **Impacto/cenário:** uma solicitação pode ficar sem tratamento operacional definido; ausência local dos documentos impede validar conteúdo/versão que será publicado. O startup possui proteção contra documentos ausentes. Não se afirma infração jurídica confirmada.
- **Recomendação:** definir responsáveis, prazos, critérios de retenção e exclusão, tratamento em backups e políticas aprovadas, com revisão competente. Não apagar prontuários automaticamente para “corrigir” o achado.
- **Validação futura:** homologar o processo completo com dados sintéticos, da solicitação ao encerramento e registro de decisão; verificar versão dos documentos e tratamento dos backups. A auditoria não certifica LGPD.

## NC-09 — E2E não cobre o ciclo de conta com MFA ativo

- **Severidade:** média. **Classificação:** melhoria.
- **Evidência:** `apps/web/e2e/flows.spec.cjs:20` executa NODE_ENV=test; `:49` repete fluxo em dois tamanhos; final do teste abre segurança e roda Axe nessa tela, mas não ativa MFA nem submete troca de senha/exclusão com MFA. CI usa esse arquivo em `.github/workflows/ci.yml`.
- **Impacto/cenário:** os testes existentes podem passar apesar de NC-01; verificação de produção/entrega real e acessibilidade do portal/modais não está coberta por esse E2E.
- **Recomendação:** testes de contrato/UI para MFA ligado/desligado, recovery, expiração de sessão, verificação e reset; ampliar Axe para portal/modais e smoke de produção em ambiente autorizado.
- **Validação futura:** reproduzir NC-01 com teste que falha antes da correção e passa depois; separar evidência local, CI e staging. Não chamar os dois viewports de cobertura integral de acessibilidade.
