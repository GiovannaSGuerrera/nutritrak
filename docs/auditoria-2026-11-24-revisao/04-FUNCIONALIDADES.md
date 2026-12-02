# Funcionalidades e regras de negócio

## Fluxos revisados

Cadastro, verificação, login, MFA, reset e gestão de conta; seleção de workspace e membership; pacientes/atribuições/arquivamento; avaliações antropométricas; agenda e conflitos; metas; rascunho/publicação/versionamento de planos; convites/ativação/reset do portal e projeção publicada; exportação e pedido de exclusão. Revisão predominantemente estática, com reprodução de conta em memória, não homologação ponta a ponta.

No Node, planos exigem revisão esperada e publicação valida alimentos/quantidades/unidades; o editor preenche metadados salvos. Alterações clínicas dependem de capacidade e atribuição; perfis administrativos recebem DTO restrito. Reativação de consulta verifica sobreposição novamente. Não foi realizada validação clínica dos cálculos ou dos limites antropométricos.

## NC-01 — Operações de conta com MFA

Falha confirmada de severidade média; evidências, impacto, recomendação e validação completos em [Segurança](01-SEGURANCA.md#nc-01--formulários-incompatíveis-com-mfa-ativo). É um único achado, não duas vulnerabilidades adicionais.

## NC-04 — Descarte silencioso de rascunho não salvo

- **Severidade:** média. **Classificação:** falha confirmada.
- **Evidência:** `apps/web/public/app.js:368` fecha o editor pelo botão Cancelar; `:402` usa diálogo nativo, cujo Escape fecha por padrão. Não há handler de cancelamento ou controle dirty/beforeunload nos scripts revisados. Alterações vivem no DOM até o submit em `:370`.
- **Impacto/cenário:** durante elaboração de plano, Cancelar, Escape ou recarregar descartam mudanças sem aviso. Não se trata de perda de uma versão já salva no banco.
- **Recomendação:** detectar mudanças e confirmar descarte; avaliar recuperação local somente após definir tratamento seguro de dados clínicos.
- **Validação futura:** editar plano e tentar Cancelar/Escape/recarregar; usuário deve poder continuar editando; salvar com sucesso limpa o estado de alterações pendentes.

## NC-05 — Submissão repetida na criação de plano

- **Severidade:** média. **Classificação:** risco potencial.
- **Evidência:** `apps/web/public/app.js:370` executa requisição assíncrona sem desabilitar submit ou marcar requisição em curso. A criação em `server.js`, rota POST `/api/meal-plans`, gera UUID por chamada e não usa chave de idempotência; `expectedRevision` protege edição/publicação, não criação.
- **Impacto/cenário:** clique repetido ou Enter durante latência pode criar planos duplicados. Não foi produzido registro duplicado nesta auditoria porque isso exigiria escrita.
- **Recomendação:** bloquear submissão enquanto houver requisição e adotar idempotência na criação quando apropriado.
- **Validação futura:** com latência sintética, duplo clique e Enter repetido devem produzir um único plano; erro deve reabilitar a ação sem perder campos.

## Paridade e escopo

Python segue experimental: não possui paridade integral de equipe, MFA e ciclo novo de conta. Essa diferença está documentada no README e não deve ser apresentada como regressão do backend comercial. Cobrança automática, pagamentos e notificações de nova publicação não foram identificados como implementados; são decisões de produto, não falhas de algo prometido nesta auditoria.
