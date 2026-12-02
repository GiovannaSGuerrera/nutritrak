# NutriTrack — Security Health Check

Auditoria realizada em 02/11/2026 sobre o repositório local. A análise preserva as alterações existentes e não acessa dados reais. Os estados abaixo descrevem evidências no código; não constituem certificação, pentest ou declaração de conformidade LGPD.

## 1. Resumo executivo

O projeto possui controles relevantes de hash de senhas, sessões com expiração, convites de uso único e autorização por workspace/atribuição, especialmente na API Python. O isolamento entre workspaces e pacientes está coberto por testes existentes.

Foram implementados nesta auditoria: bind de servidor configurável, headers de segurança nas respostas JSON, HSTS em produção, política de origem configurável, rate limit local para autenticação/ativação e invalidação de sessões do paciente após redefinição de senha.

Ainda impedem uma disponibilização comercial segura: MFA não identificado, persistência/sessões em memória no servidor Node, rate limit distribuído, backup/restore operacional comprovado, TLS/ingress real, monitoramento/alertas, gestão de segredos e definição de PMP. A suíte dinâmica Node não pôde ser executada neste ambiente porque o sandbox bloqueou conexões TCP locais com `EACCES`; isso foi observado inclusive em um servidor HTTP mínimo.

## 2. Arquitetura observada

- `apps/api/src/server.js`: API Node com JSON local, usada nos testes e no servidor web integrado.
- `apps/api-python/app/main.py`: API FastAPI com PostgreSQL, Alembic, sessões persistidas e autorização por membership/atribuição.
- `apps/web`: frontend estático e proxy de desenvolvimento.
- `data/store.json`: persistência local da API Node; não é adequada para múltiplas instâncias de produção.

## 3. Matriz dos 20 requisitos

| Nº | Requisito | Estado inicial | Ação realizada | Estado final |
|---|---|---|---|---|
| 01 | HTTPS | Não verificável no repositório | HSTS em produção; TLS permanece no proxy/infra | Parcialmente implementado |
| 02 | Hash de senhas | Implementado | Preservados scrypt/Argon2 existentes | Validado estaticamente |
| 03 | MFA | Não identificado | Nenhuma mudança de alto impacto | Pendente |
| 04 | Rate limit | Ausente no Node; parcial no Python | Limite local em login/cadastro/ativação Node | Parcialmente implementado |
| 05 | Validação de inputs | Parcial | Mantidos limites existentes; body máximo já presente | Parcialmente implementado |
| 06 | Sanitização | Parcial | Headers CSP/nosniff preservados; revisão completa de sinks pendente | Parcialmente implementado |
| 07 | SQL Injection | Sem concatenação identificada | Nenhuma alteração necessária | Validado estaticamente |
| 08 | Migrations | Alembic no Python; JSON no Node | Sem migração arquitetural | Parcialmente implementado |
| 09 | Rollback | Parcial | Escrita atômica do JSON existente documentada | Parcialmente implementado |
| 10 | Controle de acesso | Implementado parcialmente | Mantida autorização por workspace/atribuição | Corrigido e testado nos testes existentes |
| 11 | Expiração de sessão | Parcial | Invalidação de sessões do paciente após reset | Parcialmente implementado |
| 12 | Secrets | Não verificável operacionalmente | Nenhum segredo exposto no relatório | Pendente |
| 13 | CORS | Parcial no Python | Origem configurável/rejeição de origem não permitida no Node | Parcialmente implementado |
| 14 | Logs | Parcial | Erros não registram URLs/tokens; headers adicionados | Parcialmente implementado |
| 15 | Backups | Parcial | Sem rotina nova; depende de operação/infra | Pendente |
| 16 | Criptografia | Parcial | Hashes existentes preservados; repouso depende de infra | Parcialmente implementado |
| 17 | Dependências | Não auditado dinamicamente | Lockfile presente; auditoria de registry não executada | Não verificado |
| 18 | PMP | Ambíguo | Sem definição confiável no contexto; não implementado | Pendente |
| 19 | Monitoramento | Não identificado | Nenhum monitoramento inventado | Pendente |
| 20 | Plano de recuperação | Parcial | Necessita RPO/RTO e runbook aprovados | Pendente |

## 4. Achados

| ID | Req. | Severidade | Evidência | Impacto | Correção/status |
|---|---:|---|---|---|---|
| SHC-01 | 04 | P1 | API Node não tinha limiter | Força bruta e abuso em autenticação | Corrigido parcialmente com limiter local por IP/rota; falta armazenamento compartilhado |
| SHC-02 | 01 | P1 | TLS não está configurado no código/proxy do repositório | Dados clínicos podem trafegar sem proteção se publicado incorretamente | HSTS adicionado; TLS/redirect continuam dependentes de infraestrutura |
| SHC-03 | 10 | P1 | Persistência Node em JSON e sessões em `Map` | Concorrência, reinício e múltiplas instâncias podem afetar disponibilidade/consistência | Não alterado por exigir decisão arquitetural; Node não deve ser usado como backend de produção multi-instância |
| SHC-04 | 11 | P2 | Reset de senha do paciente não revogava todas as sessões | Sessão antiga poderia permanecer válida | Corrigido: sessões do paciente são invalidadas no reset |
| SHC-05 | 13/14 | P2 | Headers e origem não eram uniformes no Node | Clickjacking, referrer leakage e origens indevidas | Corrigido parcialmente com headers e `CORS_ORIGINS` |
| SHC-06 | 03 | P1 | Nenhum TOTP/MFA implementado | Comprometimento de senha permite acesso | Aberto; requer desenho de recuperação, armazenamento e UX |
| SHC-07 | 15/20 | P1 | Não há restore operacional comprovado | Falha/corrupção pode deixar dados indisponíveis | Aberto; requer backup criptografado e teste de restauração |

## 5. Arquivos modificados

- `apps/api/src/server.js`: bind configurável, headers, política de origem/rate limit e revogação de sessões após reset.
- `docs/SECURITY_HEALTH_CHECK.md`: este relatório.

## 6. Testes e evidências

- `node --check apps/api/src/server.js`: verificação sintática recomendada após a alteração.
- Testes unitários de `access-control.js`: passaram.
- Suíte `apps/api/test`: não concluída neste ambiente; a conexão local retornou `EACCES` antes da aplicação ser testada. Isso é limitação de execução, não evidência de falha do controle de negócio.
- Testes Python e auditoria de dependências não foram executados porque dependem de PostgreSQL/ambiente externo.

## 7. Riscos remanescentes e plano

Antes de produção: escolher uma única API de produção, usar PostgreSQL e sessão persistida/compartilhada, configurar TLS/HSTS no ingress, MFA para profissionais/admins, rate limit distribuído, gestão de segredos, backup criptografado com restore periódico, logs centralizados sem dados clínicos, alertas, retenção LGPD e runbook com RPO/RTO aprovados. Confirmar também o significado de “PMP” antes de classificar o requisito.

### Respostas objetivas

- Controles mínimos: parcialmente; há boas bases, mas não todos os controles necessários para produção.
- Atendidos com evidência estática: hash, consultas parametrizadas observadas e parte do controle de acesso/sessão.
- Corrigidos nesta auditoria: headers, bind, origem configurável, rate limit local de autenticação e revogação pós-reset.
- Riscos abertos: MFA, produção multi-instância, backups/restore, TLS real, monitoramento, secrets, dependências, PMP e LGPD operacional.
- Prontidão comercial: não demonstrada.
- Bloqueadores: infraestrutura de produção, recuperação testada, MFA, rate limiting distribuído e decisões de privacidade/retensão.
