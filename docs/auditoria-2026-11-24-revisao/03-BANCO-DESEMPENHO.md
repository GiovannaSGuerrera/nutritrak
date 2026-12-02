# Banco de dados e desempenho

## Controles observados

`apps/api/src/persistence.js:22`: schema versionado de forma inicial, JSON válido, unicidade de e-mail, FKs diferidas e índices por coleção/workspace/paciente. `:82`: BEGIN IMMEDIATE; commit valida referências e budgets de 1 MiB por registro e 32 MiB por workspace/metadados. `server.js:2422`: recarga, snapshot e rollback por requisição; fila serializada impede a corrida intra-instância observada no passado.

Python: migração inicial lê DDL congelado em `migrations/versions/0001_initial.py`; migrações 0002–0004 adicionam campos/revisão/índices. Modelos possuem FKs tenant-aware; planos e tokens utilizam row locks, agenda utiliza advisory lock em `main.py:1428`. Não se executaram SQL, migrations, EXPLAIN, benchmark ou restore nesta rodada.

## NC-02 — Paginação integral no consumidor

- **Severidade:** média. **Classificação:** falha confirmada de estratégia de carregamento, sem degradação medida.
- **Evidência:** `apps/web/public/app.js:58` percorre `nextOffset` até null e concatena todas as páginas por padrão; `loadPatients` em `:114` usa esse padrão. `server.js:154` pagina a resposta depois da construção da coleção em memória; listas como avaliações em `:1910` filtram/mapeiam antes do slice.
- **Impacto/cenário:** listas grandes continuam consumindo rede/memória e DOM proporcionalmente ao total; reduzir resposta a 200 itens não limita o trabalho total do navegador. No Node, cada página repete carga/filtros. Não foi quantificado tempo de carregamento.
- **Recomendação:** paginação efetiva na experiência, busca/filtros no servidor e projeção/consulta limitada no banco; reservar coleta integral para exportação explícita.
- **Validação futura:** com vários milhares de registros sintéticos, abrir a lista solicita apenas a página necessária; medir payload, memória, renderização e latência com budget definido pelo produto.

## NC-03 — Custo global por requisição e serialização

- **Severidade:** média. **Classificação:** risco potencial.
- **Evidência:** `persistence.js:50` inclui usuários, memberships, contas do portal, tokens e outbox globais em cada load; `:198` restaura todas as sessões ativas. `server.js:2422` repete esse processo, clona o store e passa pela fila global; SQLite usa API síncrona e BEGIN IMMEDIATE também nas leituras. Budget de metadados em `persistence.js:183` limita o tamanho, mas não elimina o custo repetido.
- **Impacto/cenário:** crescimento de identidades/sessões aumenta trabalho de tenants pequenos e pode atrasar API/worker. Acesso a dados em memória no servidor não prova exposição entre clientes; nenhuma fuga cross-tenant foi demonstrada.
- **Recomendação:** consultar somente identidade/sessão/metadados necessários, separar leituras de transações de escrita quando seguro e medir contenção da API com o worker antes de ampliar capacidade.
- **Validação futura:** carga sintética com tenants e sessões crescentes, comparação de p95/p99, memória e tempo de lock, mantendo isolamento e atomicidade.

## Limitações e evolução

O SQLite atual não fornece RLS, e o significado de vários vínculos JSON depende da aplicação. Não foi confirmado caminho explorável para contornar essas validações. Alterações futuras no schema exigirão migrações explícitas; `CREATE TABLE IF NOT EXISTS` e `schema_version=1` não representam, sozinhos, uma estratégia completa para upgrades futuros. Isso é recomendação de evolução, não corrupção observada.

Cache clínico `no-store` é adequado ao conteúdo sensível observado. Compressão é configurada no Caddy; ganhos e comportamento efetivo não foram medidos. Assets recebem política de cache no servidor, mas não houve teste de CDN ou rede real.
