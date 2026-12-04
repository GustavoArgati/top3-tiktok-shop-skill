# 🛒 Top 3 TikTok Shop — Skill para Claude Code

Skill do [Claude Code](https://claude.com/claude-code) para **afiliados do TikTok Shop Brasil**. Todo dia ela:

1. **Abre o EchoTik no seu Chrome** (pela extensão Claude in Chrome) e lê o ranking semanal dos produtos mais vendidos no Brasil.
2. **Escolhe os 3 melhores** para divulgar. Ela pontua demanda, concorrência, preço e se o produto rende um bom vídeo, e descarta categorias arriscadas.
3. Entrega para cada produto:
   - o **link**;
   - os números (preço, vendas e nota);
   - **3 ganchos engraçados**;
   - um **prompt pronto** para colar num chat novo do Claude e gerar um **vídeo animado curto (2.5D ou 3D)**, com gancho, demonstração do produto e o CTA "link do produto + segue o perfil", que serve no TikTok, no Shopee Vídeo e no Instagram;
   - o **mesmo produto na Shopee**, com link de afiliado e comissão, para postar o mesmo vídeo no **Shopee Vídeo** e no **Instagram** (Reels com o produto marcado);
   - legenda e hashtags para TikTok, Shopee e Instagram.

> ⚠️ Os números vêm do EchoTik e são **estimativas**. Confira sempre a comissão real no app do TikTok antes de adicionar o produto à vitrine.

---

## ✅ Requisitos

| O quê | Para quê | Link |
|---|---|---|
| **Claude Code** (CLI, app desktop ou extensão do VS Code) | Rodar a skill | https://claude.com/claude-code |
| **Extensão Claude in Chrome** | O Claude abrir o EchoTik no seu navegador | https://claude.ai/chrome |
| **Conta grátis no EchoTik** (logada no Chrome) | Ranking de mais vendidos do TikTok Shop | https://echotik.live |
| **Conta no Shopee Afiliados** (logada no mesmo Chrome) | Achar o mesmo produto na Shopee e pegar o link de afiliado, para postar o vídeo no Shopee Vídeo e no Instagram | https://affiliate.shopee.com.br |
| **Conta de afiliado no TikTok Shop** | Conferir comissão e adicionar à vitrine (pelo app) | App do TikTok → Central de criadores |

---

## 📦 Instalação

Escolha **uma** das opções.

### Opção 1: como plugin (recomendado, atualiza fácil)

Dentro do Claude Code, digite os dois comandos:

```
/plugin marketplace add GustavoArgati/top3-tiktok-shop-skill
/plugin install top3-tiktok-shop@top3-tiktok-shop-skill
```

Depois reinicie o Claude Code. Para atualizar no futuro:

```
/plugin marketplace update top3-tiktok-shop-skill
```

### Opção 2: copiando a pasta da skill

**Windows (PowerShell):**
```powershell
git clone https://github.com/GustavoArgati/top3-tiktok-shop-skill.git "$env:TEMP\top3-tiktok-shop-skill"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\top3-tiktok-shop-skill\plugins\top3-tiktok-shop\skills\top3-tiktok-shop" "$env:USERPROFILE\.claude\skills\"
```

**Mac / Linux (Terminal):**
```bash
git clone https://github.com/GustavoArgati/top3-tiktok-shop-skill.git /tmp/top3-tiktok-shop-skill
mkdir -p ~/.claude/skills
cp -R /tmp/top3-tiktok-shop-skill/plugins/top3-tiktok-shop/skills/top3-tiktok-shop ~/.claude/skills/
```

Reinicie o Claude Code. A skill fica disponível em todos os seus projetos.

> Quer a skill só num projeto? Copie a pasta `top3-tiktok-shop` para `.claude/skills/` dentro da pasta do projeto, em vez de `~/.claude/skills/`.

---

## ▶️ Como usar

1. Abra o Chrome com a extensão Claude in Chrome ligada e o **EchoTik logado**.
2. Abra o Claude Code numa pasta só para isso (ex.: `Desktop/tiktok-shop`).
3. Digite um destes:
   - `/top3-tiktok-shop` (instalação pela opção 2)
   - `/top3-tiktok-shop:top3-tiktok-shop` (instalação como plugin)
   - ou só escreva: **"top 3 de hoje"**
4. Leia o relatório no chat. Para cada produto:
   - abra o link e baixe as fotos para `produtos/AAAA-MM-DD/<n>/`;
   - abra um **chat novo** do Claude e cole o **prompt do vídeo**;
   - no app do TikTok, busque o produto no marketplace de afiliados, **confira a comissão** e adicione à vitrine.

### O que a skill cria na sua pasta

```
relatorios/AAAA-MM-DD.md   ← relatório do dia
produtos/AAAA-MM-DD/1..3/  ← onde você coloca as fotos de cada produto
historico.csv              ← evita repetir produtos dos últimos 7 dias
```

### Tem mais de um Chrome conectado?

Na primeira vez, a skill pede para você clicar em **"Connect"** no Chrome certo. Para ela escolher sozinha das próximas vezes, adicione esta linha ao `CLAUDE.md` do seu projeto (a skill mostra o deviceId para você):

```
Navegador do top3-tiktok-shop: <deviceId>
```

---

## 🎬 Exemplo de saída

Veja [`exemplos/relatorio-exemplo.md`](exemplos/relatorio-exemplo.md).

---

## 🆘 Não saiu o prompt do vídeo?

1. Confira o comando: instalada como plugin, a skill se chama `/top3-tiktok-shop:top3-tiktok-shop`.
2. Atualize para a versão mais nova (1.2.0 ou acima), que torna o prompt de vídeo obrigatório:
   ```
   /plugin marketplace update top3-tiktok-shop-skill
   ```
   Depois reinicie o Claude Code.
3. Se ainda assim não vier, cole este prompt manual no chat (faz a rotina inteira sem a skill):

```
Quero que você faça a minha rotina diária de afiliado do TikTok Shop Brasil. Siga tudo à risca e escreva TUDO aqui no chat.

1) PESQUISA: use o Claude in Chrome (carregue as ferramentas mcp__claude-in-chrome__* numa chamada só). Se houver mais de um Chrome conectado, use switch_browser para eu escolher. Abra uma aba nova em https://echotik.live/products/leaderboard/top-sold, confira se a região é Brasil, clique em "Weekly/Semanalmente" e leia a lista com um único get_page_text. NÃO clique em filtros de categoria (o plano grátis bloqueia rápido). Se aparecer aviso de limite ou de plano pago, não clique em assinar: use o que já leu. Pegue o link de cada produto pelo href do nome (/products/<ID>) e monte https://www.tiktok.com/view/product/<ID>?region=BR. Não abra páginas do tiktok.com (dão CAPTCHA). Feche a aba no fim.

2) ESCOLHA: escolha os 3 melhores do ranking. Pontue demanda (30%), se rende um vídeo animado legal mostrando o problema e a solução (30%), concorrência baixa = poucos influenciadores (15%), preço de impulso R$20–150 (15%) e comissão (10%). Descarte suplementos, remédios, promessas de saúde ou estética, réplicas, roupa íntima e nota abaixo de 4,3. Se existir historico.csv nesta pasta, não repita produtos dos últimos 7 dias.

3) PARA CADA PRODUTO, ME ENTREGUE:
- Link, nome para buscar no app, preço, vendas na semana, nota, número de influenciadores, comissão (ou "conferir no app"), nota de 0 a 10 e por que vale.
- Estilo do vídeo: 2.5D (cômico, com personagens) ou 3D (produto girando, bom para gadget e decoração), com o motivo.
- 3 GANCHOS DE ATAQUE ENGRAÇADO (marque o melhor com ⭐): uma frase que zoa quem está assistindo, falando com "você". Ex.: "Você dorme num lençol tão velho que ele já tem CPF", "Seu cabelo acordou mais revoltado que você na segunda-feira", "Você ainda tem uma gaveta cheia de cabo embolado? Sua casa tá parecendo loja de sucata". Zoe a situação ou o hábito, nunca humilhe a aparência da pessoa (peso, cor, idade).
- Quais fotos baixar, para salvar em produtos/AAAA-MM-DD/<n>/.
- UM PROMPT PRONTO, num bloco de código, para eu colar num chat novo do Claude que vai FAZER o vídeo. Esse prompt tem que ser completo e independente, neste formato:
  "Faça um vídeo animado curto em [2.5D|3D], vertical 9:16, de 15–25 s, para eu postar como afiliado no TikTok Shop.
  PRODUTO: <nome> — <descrição física>. Link: <link>. A foto real está em produtos/AAAA-MM-DD/<n>/; o produto no vídeo tem que ficar IGUAL à foto.
  O QUE ELE FAZ / PROBLEMA QUE RESOLVE: <2–3 linhas>.
  ROTEIRO: 1) (0–3 s) GANCHO: cena cômica exagerada do problema + narração com a frase de ataque + texto na tela em CAIXA ALTA. 2) e 3) cenas mostrando a solução e cada coisa que o produto faz (antes/depois, uso), com narração e texto. 4) (últimos 3–4 s) CTA: produto em destaque + narração 'Clica no link do produto aqui no vídeo e segue o perfil pra mais achadinhos!' + texto '🛒 LINK DO PRODUTO AQUI + SEGUE O PERFIL'.
  ESTILO: cores, cenário, ritmo rápido; narração em português do Brasil, voz animada e bem-humorada; música leve; legendas grandes e chamativas. Não mostre nada que o produto não faz. Se já existir um pipeline de vídeo animado no projeto, reaproveite. Mostre 2 ou 3 quadros de teste antes do render final. Entregue o MP4 e uma capa."
- O MESMO produto na Shopee: abra https://affiliate.shopee.com.br (já estou logado), busque o produto igual (mesma foto, cor e tamanho) e me passe o link de afiliado, o preço e a comissão. Se não houver igual, diga "não achei igual na Shopee".
- Legenda e 3 a 5 hashtags para TikTok, Shopee Vídeo e Instagram Reels (no Instagram eu marco o produto da Shopee no Reels).

4) No fim: "Comece pelo #N" e o motivo, e os lembretes: números são estimativas do EchoTik; conferir comissão no app e adicionar à vitrine; o produto do vídeo tem que ser igual ao da foto. Salve tudo também em relatorios/AAAA-MM-DD.md, crie as pastas produtos/AAAA-MM-DD/1, 2 e 3 e acrescente os 3 produtos em historico.csv (data,produto,link,preco,comissao,formato).
```

---

## ⚠️ Limitações e boas práticas

- **EchoTik grátis:** dá poucas consultas por dia, e o limite renova diariamente. A skill gasta o mínimo e mostra o top 10 semanal. Se bater o limite, ela usa o que já leu.
- **CAPTCHA do TikTok:** o Claude não abre as páginas dos produtos no tiktok.com, porque elas pedem verificação. Você baixa as fotos pelo link.
- **O marketplace de afiliados funciona só no app do celular.** Por isso a pesquisa no PC é feita pelo EchoTik.
- **Vídeos honestos:** o produto no vídeo tem que ser igual ao real. Não use preço falso, escassez inventada nem promessa milagrosa, e não faça zoeira que humilhe pela aparência. O TikTok Shop pune com remoção do vídeo e perda de comissão.
- **Categorias descartadas automaticamente:** suplementos, remédios, promessas de saúde ou estética, réplicas, roupa íntima e produtos com nota abaixo de 4,3.

---

## 🗂️ Estrutura do repositório

```
.claude-plugin/marketplace.json                       ← marketplace de plugins do Claude Code
plugins/top3-tiktok-shop/.claude-plugin/plugin.json   ← manifesto do plugin
plugins/top3-tiktok-shop/skills/top3-tiktok-shop/SKILL.md  ← a skill
exemplos/relatorio-exemplo.md                         ← exemplo de relatório
```

## 🤝 Contribuindo

Issues e pull requests são bem-vindos: melhorias no prompt, novas fontes de dados ou outros países.

## 📄 Licença

[MIT](LICENSE). Este projeto não é afiliado ao TikTok, ao EchoTik nem à Anthropic.
