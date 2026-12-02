# Evidências, método e limitações

## Baseline e preservação

Commit: `14dae0c1caca7ce503c7b80825fa7fe1b46ffb70`. O status inicial não possuía alteração de arquivo rastreado e listava quatro entradas não versionadas preexistentes: `apps/api/test-data/`, `apps/api/test-data2/`, `docs/SECURITY_HEALTH_CHECK.md`, `tmp-test-data/`. Nenhuma delas foi modificada por ferramentas desta auditoria.

Não foi encontrado AGENTS.md na listagem normal do projeto. Skills lidas: security-review, web-design-guidelines, verification-before-completion e supply-chain-risk-auditor. O fluxo coletor desta última não foi executado por exigir artefatos/cache adicionais; não foram alegadas suas medições. As ferramentas foram selecionadas pela possibilidade de operar sem escrita. Nenhum subagente foi iniciado.

Hash agregado de 151 caminhos rastreados e seus conteúdos, calculado antes da criação dos relatórios: `79131d7b239b10cbe15d343ec40d3eb4042f698c7133f72f2e8b19d2ae1535d8`. Verificação final repete o mesmo algoritmo e compara status/diff; ver registro de encerramento. O hash é de conteúdo/caminhos, não de timestamps/permissões. Não foi feito inventário byte a byte de arquivos ignorados ou dados reais.

## Escopo efetivamente examinado

Inventário de apps/scripts/infra/CI/docs; README e auditorias prévias; módulos Node de servidor, autorização, persistência, conta, TOTP, e-mail/worker, políticas, backup e CLI de armazenamento; frontend principal, conta, portal, políticas, HTML/CSS/configuração; FastAPI rotas/validação/autorização, security/database/models, migrações e testes; Compose/Caddy/Dockerfiles; manifestos/locks e configuração de lint/tipos/E2E.

A revisão combinou leitura de módulos completos menores, trechos de rotas/middleware e buscas direcionadas nos módulos extensos. Não foi uma prova formal, análise de todas as combinações de payloads ou revisão manual de cada linha das dependências. Nenhuma área recebeu aprovação integral apenas por ausência de achado.

## Evidências de execução

Os comandos de sintaxe/lint/tipos/formatação foram chamados diretamente pelos executáveis Node instalados, evitando pnpm/Corepack, instalação ou downloads. Uma execução consolidada registrou exit 0 individual para cada check. TSC possui noEmit e não possui incremental habilitado; ESLint não usou fix/cache; Prettier usou check. Testes selecionados foram lidos antes e operam somente sobre objetos sintéticos/crypto.

Python usou leitura de fontes e `ast.parse` via stdin com `-B`: 14 arquivos, sem imports de aplicação, SQL, cache ou pyc. O handler de conta foi chamado por script via stdin, com segredo/senha sintéticos, maps e respostas em memória. Não foram criados scripts de prova em disco nem chamados endpoints reais.

Consulta OSV em memória: 111 versões npm + 46 Python = 157 entradas; 157 resultados, affected vazio. Limite de 20 segundos para rede. Referência da API: [OSV QueryBatch](https://google.github.io/osv.dev/api/#operation/OSV_QueryBatch). A consulta envia versões públicas ao serviço de advisories, sem dados do SaaS.

Referência de UI consultada: [Web Interface Guidelines](https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md). Critérios são orientação de revisão, não certificação WCAG.

## Não executado e motivo

- Aplicação/servidor: startup cria diretórios/banco e leituras HTTP podem persistir limites/sessões.
- Node integração/E2E/Python DB/Alembic/benchmark/backup/restore: produzem arquivos, dados ou mutações; contrariam o limite de somente Markdown.
- Docker build/compose up, install, deploy, CI remoto e operações em serviços: fora do escopo de leitura autorizado.
- Figma: usuário confirmou ausência de arquivo; nenhuma comparação pôde ocorrer.
- Browser atual: não iniciado servidor nem perfil browser; revisão visual apenas estática. Screenshots antigas não foram tratadas como observação atual.
- Dados locais, `.env`, stores/logs clínicos, contas e serviços reais: não foram abertos ou usados. Gestão de segredos/histórico Git completo não recebeu varredura exaustiva.
- Volume criptografado, firewall, DNS/TLS, SMTP real, backup externo, política aprovada, grants e monitoramento: sem evidência externa atual acessível. Permanecem não verificáveis, não falhas automaticamente confirmadas.

## Registro de encerramento

Somente dez arquivos `.md` novos nesta pasta são entregáveis desta rodada; os relatórios antigos permanecem intactos. A conferência executada mostrou `git diff --exit-code` limpo para arquivos rastreados, o mesmo hash agregado dos 151 arquivos, dez Markdown e zero links locais quebrados. O status contém somente a pasta nova adicional às quatro entradas não versionadas iniciais. Não há alegação de testes completos, pentest, compatibilidade integral ou conformidade jurídica.
