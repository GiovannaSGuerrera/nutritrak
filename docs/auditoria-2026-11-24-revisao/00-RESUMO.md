# Reauditoria NutriCare — 24/11/2026

## Parecer e limites

O código apresenta evolução relevante em persistência, autenticação, isolamento e validação. A prontidão comercial continua **não demonstrada**: homologação operacional e decisões de privacidade permanecem sem evidência atual acessível. Não foi confirmada vulnerabilidade crítica nesta revisão; isso não equivale a aprovação de segurança.

Referência: commit `14dae0c1caca7ce503c7b80825fa7fe1b46ffb70`, árvore local com arquivos não versionados preexistentes. Data no fuso America/Sao_Paulo. O produto se identifica como NutriTrack no código e como NutriCare na pasta/solicitação.

Esta revisão foi exclusivamente de auditoria. Foram criados apenas os dez arquivos Markdown desta pasta. Nenhuma correção, instalação, deploy, migração, envio de mensagem ou acesso a dados clínicos foi realizado. Relatórios antigos foram preservados.

## Prioridades

| ID | Severidade | Classificação | Resultado |
|---|---|---|---|
| NC-01 | Média | Falha confirmada | MFA impede troca de senha e solicitação de exclusão pelos formulários atuais |
| NC-02 | Média | Falha confirmada | Interface busca automaticamente todas as páginas das listas |
| NC-03 | Média | Risco potencial | Cada requisição API carrega metadados globais e todas as sessões ativas |
| NC-04 | Média | Falha confirmada | Editor permite descartar alterações sem aviso |
| NC-05 | Média | Risco potencial | Salvar novo plano admite submissões repetidas durante a requisição |
| NC-06 | Alta | Risco potencial | Operação, SMTP, TLS e recuperação real continuam sem homologação demonstrada |
| NC-07 | Alta | Risco potencial | Políticas e processo de retenção/exclusão clínica continuam sem homologação demonstrada |
| NC-08 | Média | Melhoria | Tipagem estrita deixa os principais módulos legados fora do escopo |
| NC-09 | Média | Melhoria | E2E não cobre ciclo de conta com MFA ativo nem produção real |
| NC-10 | Baixa | Falha confirmada | Diálogo genérico não possui nome acessível explícito |
| NC-11 | Baixa | Falha confirmada | Login do paciente usa autocomplete de criação de senha |
| NC-12 | Baixa | Falha confirmada | Documentos de prontidão apresentam estados incompatíveis |
| NC-13 | Baixa | Melhoria | Metadados públicos e estratégia de indexação não estão definidos por página |

Total: 13 achados únicos, sendo 6 falhas confirmadas, 4 riscos potenciais e 3 melhorias; 2 altos, 7 médios e 4 baixos. As severidades descrevem o cenário citado, não incidentes ocorridos. NC-02 confirma o comportamento de carregamento; não afirma lentidão medida.

## Verificações atuais

Sintaxe Node/web, ESLint, Prettier em modo check e TypeScript noEmit: aprovados. Três testes sem escrita de autorização/TOTP: aprovados. Sintaxe Python por AST: 14 arquivos aprovados. Reprodução sintética em memória: duas respostas 403 confirmam NC-01. OSV: zero correspondências para 111 versões npm e 46 Python extraídas dos lockfiles; não é garantia de ausência de vulnerabilidades.

Não foram repetidas suítes que criam SQLite, diretórios, relatórios de browser ou dados PostgreSQL. Os resultados de 17 testes Node, 14 Python e 2 E2E nos documentos antigos são **históricos**, não resultados desta rodada.

## Relatórios

- [Segurança e dependências](01-SEGURANCA.md)
- [Código e arquitetura](02-CODIGO-ARQUITETURA.md)
- [Banco de dados e desempenho](03-BANCO-DESEMPENHO.md)
- [Funcionalidades e regras de negócio](04-FUNCIONALIDADES.md)
- [Design, UX, acessibilidade, Figma e SEO](05-DESIGN-UX.md)
- [Testes e operação](06-TESTES-OPERACAO.md)
- [Reavaliação de auditorias anteriores](07-REAUDITORIA-ANTERIORES.md)
- [Plano recomendado, sem implementação](08-PLANO.md)
- [Método, evidências e limitações](09-EVIDENCIAS-LIMITACOES.md)

Figma: o usuário informou que não existe arquivo de referência. As capacidades da integração foram consultadas, mas não houve leitura de design, comparação visual ou edição no Figma. A interface foi revisada estaticamente; contraste renderizado, responsividade real e tecnologias assistivas não receberam aprovação nesta rodada.
