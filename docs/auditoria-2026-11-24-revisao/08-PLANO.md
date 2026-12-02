# Plano recomendado — nenhuma implementação

| Ordem | Itens | Trabalho recomendado | Condição de validação |
|---|---|---|---|
| 1 | NC-01/09 | Corrigir contratos/formulários de conta com MFA e adicionar regressão UI/API | Operações com código válido funcionam; inválido/replay continuam negados |
| 2 | NC-06/07 | Fechar homologação operacional e privacidade antes de dados reais | Release, SMTP/TLS, restore independente, alertas, políticas e responsáveis documentados |
| 3 | NC-04/05 | Proteger rascunhos e submissões repetidas | Cancelar/Escape preservam escolha; envio duplicado não cria duplicatas |
| 4 | NC-02/03 | Paginar experiência e reduzir recarga global | Budgets de payload/memória/p95 definidos e medidos com dados sintéticos |
| 5 | NC-10/11 | Nomear diálogo e corrigir semântica de autofill | Árvore acessível/teclado e gerenciadores de senha homologados |
| 6 | NC-08 | Ampliar contratos e modularização incremental | Typecheck cobre domínios críticos sem regressão comportamental |
| 7 | NC-12/13 | Definir documentação corrente e estratégia de páginas públicas | Checklist por commit e metadados/robots por intenção de página |

Estimativas de esforço não foram inventadas: dependem da capacidade da equipe, ambientes e decisões de produto. Não é necessário adotar outro framework para resolver os achados demonstrados.

## Verificação futura em ambiente autorizado

Executar suítes completas contra armazenamento descartável, incluindo isolamento negativo de dois tenants, papéis sem acesso clínico, revogação, sessão expirada, tokens únicos concorrentes, agenda concorrente e edição stale. Homologar startup produtivo, políticas, canal de e-mail, portal e exports. Restaurar backup em destino novo e medir RPO/RTO. Testar teclado, leitores de tela e navegadores-alvo.

Essas ações podem criar dados/arquivos/serviços e por isso **não foram executadas nesta tarefa de leitura**. O plano é um entregável de auditoria, não autorização de implementação, publicação ou alteração de infraestrutura.
