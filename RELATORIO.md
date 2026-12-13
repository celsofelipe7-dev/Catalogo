# Relatório de análise e alterações — Catálogo J. Edivaldo

Data: 13/12/2026

## 1. Resumo da análise
Revisão de código, estrutura e fluxos do `index.html` (36 produtos). Verificações automáticas: IDs únicos, categorias com filtro, existência de todas as imagens referenciadas, tamanho das imagens, arquivos meta (favicon/og-image). Após as alterações, teste de comportamento simulado (jsdom): 0 erros de JavaScript, 36 cards renderizados, fluxo do orçamento validado.

**Estava correto:** dados consistentes, imagens leves (máx. 0,4 MB) com carregamento sob demanda e fallback, orçamento persistido em localStorage com tolerância a falhas, SEO básico, foco preso nos painéis e ESC para fechar.

## 2. Alterações realizadas

| # | Alteração | Onde |
|---|-----------|------|
| 1 | **Nome e paróquia obrigatórios** para liberar o WhatsApp: botão bloqueado, aviso na tela, validação também dentro de `sendWhatsApp()`; removidos os textos "Não informado/Não informada" | `index.html` |
| 2 | Campos com `maxlength=80`, `autocomplete` (nome/organização) e **persistência** em localStorage (não perde ao recarregar) | `index.html` |
| 3 | Limpeza do repositório: removidas do git `index(1).html`, `index(2).html` (páginas duplicadas públicas) e 14 `.jpg` soltos na raiz (cópias idênticas das de `images/`, verificado byte a byte) | git |
| 4 | Os dois HTML antigos foram guardados em `_arquivo-local/`; zips, `catalogo-jedivaldo_2.html`, `files (1)/` e pastas `Castiçais…` adicionados ao `.gitignore` (nada foi apagado do disco, exceto as cópias `.jpg` da raiz) | `.gitignore` |
| 5 | Lista de produtos extraída para **`products.js`** (separação dados × lógica) | `products.js`, `index.html` |
| 6 | **SEO:** removido `availability: InStock` dos dados estruturados (peças feitas sob encomenda; evita marcação enganosa) | `index.html` |
| 7 | **Acessibilidade:** foto do card e miniaturas da galeria operáveis por teclado (`role=button`, `tabindex`, Enter/Espaço); `:focus-visible` global e nos campos; painel e galeria fechados com `inert` (não recebem foco); `prefers-reduced-motion`; `<main>` e link "Ir para o catálogo" | `index.html` |
| 8 | README reescrito (estrutura, edição, fluxo, pendências) | `README.md` |

## 3. Decisões
- **Preços "A definir" (28 produtos):** mantidos de propósito — o cliente ainda enviará os valores. Basta editar em `products.js`; o schema de preço do Google só é gerado quando houver valor numérico.

## 4. Pendências / pontos em aberto
- Inserir os preços quando o cliente enviar.
- `precoBanho` (3 conjuntos) não é exibido nem enviado — definir se deve aparecer.
- `images/beneditino5/6/7.jpeg` sem uso; incluir em algum produto ou remover.
- Quando o preço de um produto for conhecido, avaliar reintroduzir disponibilidade (`PreOrder`/`InStock`) no schema.
- Alterações **ainda não commitadas** nem publicadas.

## 5. Como validar manualmente
1. Adicionar uma peça → abrir o orçamento → botão do WhatsApp bloqueado com aviso.
2. Preencher só o nome (ou só a paróquia) → continua bloqueado.
3. Preencher os dois → botão liberado; mensagem abre com nome e paróquia.
4. Recarregar a página → nome, paróquia e lista continuam.
5. Navegar com Tab: foto do card abre a galeria com Enter; foco visível.
