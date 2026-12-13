# Catálogo J. Edivaldo Arte Sacra

Catálogo online de peças litúrgicas (castiçais, cruzes, turíbulos, conjuntos de altar) da J. Edivaldo Arte Sacra — São João Del Rei, MG.

Site estático em HTML/CSS/JS puro (sem build, sem dependências). Solicitação de orçamento integrada com WhatsApp. Publicado no Vercel.

## Estrutura
- `index.html` — página do catálogo (estilos, marcação e lógica)
- `products.js` — **lista de produtos** (nomes, medidas, preços, fotos). É aqui que se edita o catálogo
- `images/` — fotos dos produtos, em subpastas por conjunto/produto; `images/meta/` guarda favicon e imagem de compartilhamento
- `robots.txt`, `sitemap.xml` — SEO
- `RELATORIO.md` — histórico do que foi analisado, alterado e o que está pendente

## Editar produtos
Abra `products.js`. Cada produto tem `id`, `name`, `category`, `desc`, `specs`, `precoMetal`, `precoNiq`, `images`, etc. (os campos estão descritos no topo do arquivo).
Com 2 ou mais fotos em `images`, o card mostra o contador e abre a galeria automaticamente.

**Preços:** enquanto o preço não for definido, use `'A definir'`. Ao receber os valores, troque o texto por, por exemplo, `'R$ 1.850,00'` — o site e os dados para o Google (SEO) se atualizam sozinhos.

## Fluxo de orçamento
1. O cliente adiciona peças ao orçamento (a lista fica salva no navegador).
2. No painel, **é obrigatório preencher o nome e a paróquia**; sem isso o botão do WhatsApp fica bloqueado e aparece um aviso.
3. O botão abre o WhatsApp com a mensagem pronta contendo os dados e as peças.
Número do WhatsApp: `CONFIG.whatsappNumber` no `<script>` do `index.html`.

## Acessibilidade
Foto do card e miniaturas da galeria abrem pelo teclado (Enter/Espaço), foco visível, link "Ir para o catálogo", painéis fechados não recebem foco, respeita "reduzir movimento" do sistema.

## Pendências
- Preços de 28 produtos ("A definir") — aguardando o cliente.
- `precoBanho` existe em 3 conjuntos mas não é exibido nem enviado ao WhatsApp (decidir se deve aparecer).
- Fotos `images/beneditino5/6/7.jpeg` ainda não usadas por nenhum produto.

Veja o detalhe em [RELATORIO.md](RELATORIO.md).
