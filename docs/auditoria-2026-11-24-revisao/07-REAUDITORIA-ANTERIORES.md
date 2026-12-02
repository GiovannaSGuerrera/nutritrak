# Reavaliação dos achados anteriores

## Critério

“Corrigido no código” significa que a correção foi identificada estaticamente no commit atual; não significa que a suíte HTTP foi repetida. As evidências históricas do tracker são preservadas como históricas. “Parcialmente corrigido” mantém a parcela residual explícita. A matriz abaixo usa como referência mais recente `docs/audit/REMEDIATION_TRACKER.md`, complementada pelos relatórios de outubro/novembro.

| Anterior | Estado nesta rodada | Evidência atual / limite |
|---|---|---|
| AUD-001 DTO administrativo Python | Corrigido no código | `main.py:757`, `:897`, `:1498`: campos clínicos condicionais; sem novo teste DB |
| AUD-002 reset Node concorrente | Corrigido no código | `server.js:2341`: fila + transação/rollback; consumo de token; concorrência não repetida |
| AUD-003 cadastro concorrente | Corrigido no código | Mesmo despacho serial e `persistence.js:27`: e-mail unique |
| AUD-004 JSON/sessões voláteis | Parcialmente corrigido | SQLite WAL, sessões persistidas; perfil de uma instância, NC-03/06 |
| AUD-005 PATCH altera estado antes de recusar | Corrigido no código | Validação prévia e snapshot/rollback em `server.js:2443` |
| AUD-006 arquivamento portal Python | Corrigido no código | canonical_status e portal_principal; teste de cookie antigo não repetido |
| AUD-007 ciclo de credenciais | Parcialmente corrigido | Backend implementado; incompatibilidade UI com MFA em NC-01; SMTP não homologado |
| AUD-008 controle de abuso | Parcialmente corrigido | Limiter SQLite persistente e Python com lock/limpeza; topologia real/carga não verificadas |
| AUD-009 operação/recuperação | Não verificável externamente | Ainda pendente de evidência atual; NC-06 |
| AUD-010 privacidade | Parcialmente corrigido | Exportação/pedido/bloqueio técnico presentes; NC-07 |
| AUD-011 publicação Python incompleta | Corrigido no código | normalize_meals/validações de publish; sem nova execução DB |
| AUD-012 concorrência de revisão/reset | Corrigido no código | expectedRevision, row locks Python, fila Node; sem novo teste concorrente |
| AUD-013 listagens/N+1 | Parcialmente corrigido | Paginação e agregado de metas presentes; coleta integral pelo cliente permanece NC-02 |
| AUD-014 paridade/campos Python | Parcialmente corrigido | Campos de metas/dashboard presentes; Python continua experimental, sem paridade de conta/equipe |
| AUD-015 dependências | Corrigido no escopo consultado | Locks/hashes e zero matches OSV atuais; imagens/OS/manutenção não avaliados |
| AUD-016 origem Node | Corrigido no código | Guardas explícitas de produção em `server.js:18`, `:308` |
| AUD-017 migração mutável | Corrigido no código | DDL congelado + migrações0002–0004; execução Alembic não repetida |
| AUD-018 labels | Parcialmente corrigido | labels/aria-labelledby/MutationObserver presentes; NC-10 e revisão assistiva pendente |
| AUD-019 CSP vs inline styles | Corrigido no código observado | CSS extraído e gráfico SVG; sem prova browser/CSP atual |
| AUD-020 gates/cobertura | Parcialmente corrigido | CI/checks presentes; checks sem escrita passam; remoto não verificado, NC-09 |
| AUD-021 concentração/tipagem | Parcialmente corrigido | Módulos extraídos; legado principal excluído do check, NC-08 |
| AUD-022 Python payload livre | Corrigido no código observado | StrictInput, bounds e allowlists em `main.py`; não prova todos os payloads |
| AUD-023 reativação de consulta | Corrigido no código | Conflito revalidado N/P; teste concorrente não repetido |
| AUD-024 editor perde metadados | Corrigido no código | `app.js:398`: prefill de nome/objetivo/datas/orientações |
| AUD-025 SMTP ignora mensagem pronta | Corrigido no código | `mail-worker.js:17`: seleção de elegíveis/expirados antes do LIMIT; SMTP real não testado |

## Relatórios antigos adicionais

| Fonte/IDs | Reavaliação |
|---|---|
| `docs/auditoria/SEGURANCA_E_RISCOS.md` R-01/R-09 | Parcialmente corrigidos por SQLite e restrição de uma instância; JSON permanece desenvolvimento |
| R-02 | Ainda presente como ausência de paridade experimental; não é o backend comercial selecionado |
| R-03/R-08 | Corrigidos no código: new_login/portal_session usam TTL configurado; sem teste temporal atual |
| R-04/R-06 | Corrigidos no código: limites Node e limpeza de RateLimitHit Python |
| R-05 | Não verificável fora do ambiente local: credencial sintética de teste não prova segredo produtivo; não foi publicada no relatório |
| R-07/R-10 | Não verificáveis operacionalmente; topologia/segredos/TLS em NC-06 |
| R-11 | Parcialmente corrigido: cache-control e CSP presentes, implantação real não testada |
| `SECURITY_HEALTH_CHECK.md` SHC-01/03/05/06 | Correções técnicas identificadas: limites, SQLite, origem/headers e MFA; NC-01/03/06 delimitam o residual |
| SHC-04 | Código de reset revoga sessões do paciente; sem repetição do fluxo HTTP |
| SHC-02/07 | Não verificáveis externamente: TLS e recuperação real em NC-06 |
| `MULTITENANT_AUDIT_SUMMARY.md` ausência de workspace/papéis/TTL | Diagnóstico histórico superado no código atual: membership, atribuição e TTL existem; testes puros passaram |
| `INTEGRATED_AUDIT.md` e `SAAS_READINESS_AUDIT.md` | Riscos centrais de persistência, sessão, abuso, tenant, cobertura e operação mapeados acima; propostas arquiteturais não foram tratadas como defeitos automaticamente |

Não se somam IDs antigos aos novos para inflar contagens. Não foram reabertas falhas como confirmadas apenas porque um relatório histórico ainda as descreve. A contradição entre documentos vigentes é NC-12.
