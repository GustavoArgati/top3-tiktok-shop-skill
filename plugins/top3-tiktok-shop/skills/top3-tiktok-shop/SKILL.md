---
name: top3-tiktok-shop
description: Pesquisa no EchoTik (pelo Claude in Chrome) os produtos mais vendidos do TikTok Shop Brasil, escolhe os 3 melhores para um afiliado divulgar e entrega para cada um o link e um prompt pronto para colar num chat novo do Claude, que produz um vídeo animado curto (2.5D ou 3D) com gancho engraçado, demonstração e CTA. Use quando o usuário disser "top 3 de hoje", "produtos do dia", "o que eu anuncio hoje" ou "/top3-tiktok-shop".
---

# Top 3 TikTok Shop do dia

Rotina diária para afiliados do TikTok Shop Brasil:
1. O usuário chama a skill.
2. Você pesquisa os produtos mais vendidos no Chrome dele (EchoTik), escolhe 3 e escreve o relatório.
3. Para cada produto, você entrega um **prompt de vídeo**. Ele cola esse prompt num **chat novo do Claude**, e esse chat produz um vídeo animado curto (2.5D ou 3D) mostrando o produto.

Qualquer nicho serve. Seja econômico: carregue as ferramentas do Chrome numa chamada só, leia as páginas como texto e evite screenshots desnecessários.

## 1. Pesquisar (Claude in Chrome + EchoTik)

1. Carregue as ferramentas numa chamada `ToolSearch`: `select:mcp__claude-in-chrome__list_connected_browsers,mcp__claude-in-chrome__select_browser,mcp__claude-in-chrome__switch_browser,mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__find,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__tabs_close_mcp`.
2. **Escolha o navegador:**
   - Se o `CLAUDE.md` ou a memória do usuário tiver uma linha `Navegador do top3-tiktok-shop: <deviceId>`, chame `select_browser` com esse deviceId.
   - Se não tiver e só houver um Chrome conectado, use esse.
   - Se houver vários, chame `switch_browser`: ele clica em "Connect" no Chrome certo. Depois chame `list_connected_browsers`, veja qual está `inUse` e sugira salvar o deviceId no `CLAUDE.md` com a linha acima.
3. Chame `tabs_context_mcp` com `createIfEmpty: true`. Abra `https://echotik.live/products/leaderboard/top-sold` e confira se a região é **Brasil** e se o usuário está logado; se não estiver, peça para ele logar com a conta grátis. Clique em **"Semanalmente" / "Weekly"** e leia tudo com **um único** `get_page_text`.
   - O plano grátis tem **pouquíssimas consultas por dia**: mudar para semanal e mais um clique num filtro já pode bater o limite, e só aparece o top 10. Por isso **não clique em filtros de categoria**.
   - Se aparecer o aviso de limite do plano gratuito, não clique em assinar nem em teste pago; use o que já foi lido.
4. Os links estão no `href` do nome de cada produto (`/products/<ID>`). Pegue-os com `find` + `read_page` **na mesma página**, mesmo com a tabela borrada, e monte `https://www.tiktok.com/view/product/<ID>?region=BR`.
5. Se sobrarem menos de 3 produtos aproveitáveis, a lista pública sem login `https://echotik.live/sitemap/products/best-selling-all-products-in-brazil-on-tiktok/1` traz mais nomes, mas sem números.
6. **Não abra as páginas dos produtos no tiktok.com**: elas costumam mostrar um CAPTCHA, que você não pode resolver. O usuário baixa a foto do produto pelo link.
7. Feche a aba no fim (`tabs_close_mcp`).

Se o Chrome ou o EchoTik não funcionarem depois de 2 ou 3 tentativas, avise e peça como alternativa **2 ou 3 prints** do marketplace de afiliados no app do TikTok, ordenado por vendas, colados no chat.

Leia `historico.csv` na pasta do projeto, se existir, e **não repita produtos dos últimos 7 dias**, a menos que estejam explodindo em vendas.

## 2. Pontuar (0–10)

| Critério | Peso | O que olhar |
|---|---|---|
| Demanda | 30% | vendas da semana e total acumulado |
| **Rende um vídeo animado legal** | 30% | dá para mostrar com clareza o problema que o produto resolve e o que ele faz (transforma a casa, organiza, ilumina, limpa, facilita) |
| Concorrência | 15% | poucos influenciadores ou vídeos = oportunidade |
| Preço de impulso | 15% | R$ 20–150 |
| Comissão | 10% | se aparecer (≥ 10% é ótimo) |

**Descartar:** suplementos, remédios, promessas de saúde, emagrecimento ou resultado estético milagroso, réplicas de marca, roupa íntima, categorias restritas e nota < 4,3.

## 3. Ideia do vídeo

O vídeo **não é só para vender**: ele mostra **o problema, a solução e tudo o que o produto faz**, de um jeito divertido. Exemplos: como o produto deixa a casa mais bonita, como organiza, como facilita a rotina.

Estrutura de **15 a 25 s, 9:16**:
1. **0–3 s: gancho de ataque engraçado.** Uma frase que zoa quem está assistindo, falando direto com "você", junto com uma cena exagerada e cômica do problema. Exemplos:
   - "Sua sala no Natal tá mais triste que segunda-feira de manhã."
   - "Você dorme num lençol tão velho que ele já tem CPF."
   - "Seu pelo cresce mais rápido que o seu salário."
   - "Você ainda tem uma gaveta cheia de cabo embolado?"

   Regra: **zoa a situação ou o hábito, nunca humilha a pessoa** (peso, aparência, cor, idade). O TikTok derruba vídeo que ofende ou que usa insegurança com o corpo para vender. Dê **3 opções de gancho**, com a melhor marcada com ⭐.
2. **3–15 s: solução e demonstração.** O produto aparece **igual à foto real** e mostra cada função ou benefício, um por cena curta: antes e depois, montagem, uso.
3. **Últimos 3–4 s: CTA.** "Clica no carrinho laranja e segue o perfil pra mais achadinhos!", com o produto em destaque.

**Estilo:** escolha **2.5D** (personagens e cenário em camadas, mais cômico, bom para ganchos de zoeira) ou **3D** (produto girando, cenário de casa, bom para decoração e gadgets). Justifique em 1 linha.

**Fidelidade e honestidade:** o produto animado tem que ter a mesma forma, cor e funções da foto. Não mostre nada que ele não faz. Nada de preço falso, escassez inventada ("últimas unidades") ou depoimento falso.

## 4. O prompt para o chat de vídeo

Para cada produto, escreva um **prompt em português, completo e independente**, porque o chat novo não sabe nada desta conversa. Formato:

````
Faça um vídeo animado curto em [2.5D | 3D], vertical 9:16, de [15–25] s, para eu postar como afiliado no TikTok Shop.

PRODUTO: <nome completo> — <descrição física: formato, cor, material, partes>
Link: <link>  |  A foto real do produto está em: produtos/AAAA-MM-DD/<n>/ (vou colocar lá). O produto no vídeo tem que ficar IGUAL à foto.
O QUE ELE FAZ / PROBLEMA QUE RESOLVE: <2–3 linhas>

ROTEIRO (cenas):
1. (0–3 s) GANCHO: <cena cômica exagerada do problema>. Narração: "<frase de ataque engraçado>". Texto na tela em CAIXA ALTA: "<texto curto>".
2. (3–_ s) <cena mostrando a solução/benefício 1>. Narração: "...". Texto: "...".
3. (_–_ s) <benefício 2 / antes e depois>. Narração: "...". Texto: "...".
4. (últimos 3–4 s) CTA: produto em destaque. Narração: "Clica no carrinho laranja e segue o perfil pra mais achadinhos!". Texto: "🛒 CARRINHO LARANJA + SEGUE O PERFIL".

ESTILO: <cores, ritmo, tipo de personagem, cenário>. Narração em português do Brasil, voz animada e bem-humorada. Música de fundo leve e animada. Legendas grandes e chamativas.
Se já existir um pipeline de vídeo animado neste projeto, reaproveite-o; não recrie do zero. Antes do render final, me mostre 2 ou 3 quadros de teste. Entregue o MP4 final e uma capa.
````

## 5. Entregar

Salve `relatorios/AAAA-MM-DD.md` e crie as pastas `produtos/AAAA-MM-DD/1`, `/2` e `/3`. Escreva também o **relatório completo no chat**:

```
## #1 — Nome do produto
- Link: ...  |  Buscar no app como: "..."
- Preço R$ ... | Vendas 7d: ... (total ...) | Nota ... | Influenciadores ... | Comissão: ... ou "conferir no app"
- Pontuação X/10 — por que vale (2 linhas)
- Estilo: 2.5D / 3D — motivo
- Ganchos: ⭐ "..." / "..." / "..."
- Fotos para baixar: quais (ex.: "a principal e uma do produto em uso") → salvar em produtos/AAAA-MM-DD/1/

### Prompt para o chat de vídeo
<bloco com o prompt completo da seção 4>

### Postagem
- Legenda (até 150 caracteres) | 3 a 5 hashtags
```

No fim, coloque "**Comece pelo #N**" com o motivo e os lembretes:
- os números são estimativas do EchoTik;
- no app, busque cada produto no marketplace de afiliados, confira a comissão real e adicione à vitrine;
- confira se o produto do vídeo é igual ao da foto.

Acrescente as 3 linhas em `historico.csv` (`data,produto,link,preco,comissao,formato`). Crie o arquivo com esse cabeçalho se ele não existir.
