# Design, UX, acessibilidade, Figma e SEO

## Método e Figma

Foram consultadas as capacidades da integração Figma. A ferramenta de leitura exige fileKey; não há busca geral de arquivos entre as capacidades identificadas. O usuário informou **“não tem”** ao pedido do arquivo de referência. Portanto não houve design a consultar, sessão de arquivo, captura, alteração ou comentário no Figma. Não se afirma que a implementação coincide ou diverge de um design inexistente.

HTML, CSS e templates JS foram revisados pelas [Web Interface Guidelines](https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md), consultadas nesta rodada. As recomendações de idioma/copy foram contextualizadas para português, sem aplicar convenções editoriais inglesas indiscriminadamente.

Pontos presentes: viewport não bloqueia zoom; lang pt-BR; estilos focus-visible; reduced motion; labels envolvendo controles e associação dinâmica; botões semânticos; toast com aria-live; estados vazios/erro; breakpoints no CSS. Não houve renderização atual em browser, medição de contraste, inspeção em 390/1440 pixels ou teste de leitor de tela. Evidências antigas de Chromium/Axe não foram reapresentadas como atuais.

## NC-10 — Nome acessível do diálogo

- **Severidade:** baixa. **Classificação:** falha confirmada na marcação.
- **Evidência:** `apps/web/public/index.html:153` contém `<dialog id="modal" class="modal">` sem aria-label/aria-labelledby; `app.js:83` e `:367` injetam h2 sem vinculá-lo ao diálogo. O título visual não nomeia automaticamente o elemento dialog.
- **Impacto/cenário:** tecnologia assistiva pode anunciar diálogo sem contexto; extensão do impacto não foi medida com leitor de tela.
- **Recomendação:** associar título dinâmico ao diálogo e validar foco inicial/retorno. Preservar o comportamento modal nativo.
- **Validação futura:** árvore de acessibilidade identifica o diálogo pelo título correto em cada fluxo; teste de teclado/leitor de tela confirma entrada e retorno de foco.

## NC-11 — Autocomplete incorreto no login do paciente

- **Severidade:** baixa. **Classificação:** falha confirmada.
- **Evidência:** `apps/web/public/portal.js:42` usa autocomplete off para e-mail e `new-password` para a senha de um formulário de login.
- **Impacto/cenário:** gerenciadores de senha podem oferecer criação de senha ou deixar de preencher credenciais existentes; comportamento varia por navegador.
- **Recomendação:** usar semântica username/current-password no login, mantendo new-password na ativação/reset.
- **Validação futura:** testar login com gerenciadores de senha e autofill dos navegadores-alvo, sem salvar credenciais reais no teste.

## NC-13 — Metadados e indexação de páginas públicas

- **Severidade:** baixa. **Classificação:** melhoria.
- **Evidência:** `apps/web/public/index.html:7` fornece título único; não há meta description ou estratégia robots por rota. `legal.js:1` troca conteúdo de privacidade/termos via JavaScript, mantendo o título comum. A entrada pública é autenticação, não landing comercial.
- **Impacto/cenário:** prévias/busca podem exibir conteúdo genérico ou indexar telas de acesso indesejadas. Não houve medição de rankings, indexação ou tráfego, e ausência de robots não é vulnerabilidade de autorização.
- **Recomendação:** decidir quais páginas devem ser descobertas, definir títulos/descrições por página e noindex nas rotas de autenticação quando essa for a política do produto.
- **Validação futura:** inspecionar HTML/metadados e resultado renderizado por rota; verificar política de indexação em staging e ferramentas do buscador antes de divulgação.

## Outros achados relacionados

NC-01: campos de segundo fator ausentes; NC-04: descarte de edição; NC-05: estados de envio; NC-02: listas integrais. São problemas de implementação/usabilidade, não divergências do Figma.

Revisão visual pendente: hierarquia e contraste renderizados, texto longo, foco com teclado, zoom 200–400%, menu móvel, safe areas e alvos de toque em dispositivos reais. Não foi atribuído resultado de aprovação a esses itens.
