# Segurança e dependências

## Controles observados

- `apps/api/src/server.js:18`: produção exige SQLite e origens configuradas; exige HTTPS nas origens e chave de proteção. `:2521`: documentos legais são lidos antes de escutar conexões.
- `server.js:254`: TTL validado no servidor; `:263`: cookies HttpOnly, SameSite Strict e Secure em produção. `persistence.js:198`: sessões persistidas por hash.
- `access-control.js:49`: membership ativo; `:75`: atribuição por paciente/workspace e capacidade clínica. Dois testes puros passaram. Isso não substitui os testes HTTP de todas as rotas.
- `server.js:308`: política de origem para mutações, corpo JSON e limites; `:2341`: despacho transacional, rollback e liberação da resposta após commit. Leituras também passam por essa lógica.
- `account-security.js:65`: recuperação/verificação por hash, prazo e consumo de token; `:159`: senha atual; `:201`: segundo fator. TOTP possui proteção contra replay em `totp.js`, com vetor RFC testado.
- `server.js:543`: projeção administrativa; `:358`: portal com projeção de versões publicadas. Python possui DTO condicional em `main.py:757` e projeção de agenda em `:1498`.
- SQL Node parametrizado; Python utiliza SQLAlchemy e filtros de workspace. O schema Python contém FKs compostas entre workspace e paciente em `models.py`. Não foi identificado exploit confirmado de SQL injection, XSS, SSRF ou travessia de caminho nos caminhos examinados.
- UI usa `esc`/`portalEsc`; políticas usam `textContent`. Isso não constitui prova exaustiva de todos os sinks.
- Não foi identificado fluxo atual de upload, cobrança automática ou webhook financeiro. Não foram tratados como funcionalidades auditadas/aprovadas.

## NC-01 — Formulários incompatíveis com MFA ativo

- **Severidade:** média. **Classificação:** falha confirmada.
- **Evidência:** `apps/web/public/account.js:4` cria os formulários de senha/exclusão sem `code` ou `recoveryCode`; `:86` envia somente o próprio FormData. `apps/api/src/account-security.js:201` exige segundo fator antes dessas operações. O campo existente em `account.js:7` pertence a outro formulário.
- **Impacto/cenário:** profissional com MFA ativo e senha correta recebe 403 ao trocar senha ou solicitar exclusão pela UI. Códigos de recuperação também não podem ser enviados por esses formulários. Não foi identificado bypass de MFA; o servidor está recusando corretamente o payload incompleto.
- **Comprovação:** duas chamadas ao handler original com conta sintética, segredo cifrado em memória e persistência substituída por função que falharia se chamada retornaram `403 / Informe um código de segundo fator válido.`. Nenhum banco ou conta real foi usado.
- **Recomendação:** permitir segundo fator/recuperação em cada operação que o exige, preservando a verificação no backend e esclarecendo estado ativo/inativo.
- **Validação futura:** com MFA ativo, senha correta + código válido permitem a ação; ausência/código errado/replay são negados; código de recuperação funciona uma única vez. Exercitar a UI, não somente a API.

## Dependências: consulta atual

Foram extraídas 111 combinações nome/versão da seção `packages` do `pnpm-lock.yaml` e 46 combinações Python únicas de `requirements.lock` e `requirements-dev.lock`. A consulta em memória ao [OSV QueryBatch](https://google.github.io/osv.dev/api/#operation/OSV_QueryBatch) retornou 157 resultados e nenhuma correspondência de advisory. Apenas identificadores públicos de pacotes/versões foram enviados; nenhum arquivo ou segredo foi transmitido.

Limites: resultado temporal e dependente da cobertura do OSV; não comprova equivalência entre conteúdo instalado e lockfiles, não examina imagens/OS, scripts maliciosos sem advisory, concentração de publicadores ou manutenção dos projetos. O coletor da skill de supply chain não foi executado: gera JSON/cache e não cobre nativamente o lockfile pnpm. Não foram inferidos números de mantenedores ou reputação sem medição.

CI instala com lock congelado e `--ignore-scripts`; Python usa hashes no Dockerfile. As imagens Node/Python/Caddy/PostgreSQL usam tags mutáveis: reproduzir o conteúdo exato das imagens ainda depende da homologação operacional de NC-06. Não é CVE confirmada.

## Fora da evidência atual

TLS real, grants do banco, rotação/armazenamento de chaves, criptografia do volume, backup externo, acesso de suporte, alertas e privacidade operacional: ver NC-06/07. `.env`, bases reais e logs locais não foram abertos. Não se declara ausência universal de segredos ou conformidade jurídica.
