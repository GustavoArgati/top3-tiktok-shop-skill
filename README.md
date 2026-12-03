# 🛒 Top 3 TikTok Shop — Skill para Claude Code

Skill do [Claude Code](https://claude.com/claude-code) para **afiliados do TikTok Shop Brasil**. Todo dia ela:

1. **Abre o EchoTik no seu Chrome** (pela extensão Claude in Chrome) e lê o ranking semanal dos produtos mais vendidos no Brasil.
2. **Escolhe os 3 melhores** para divulgar. Ela pontua demanda, concorrência, preço e se o produto rende um bom vídeo, e descarta categorias arriscadas.
3. Entrega para cada produto:
   - o **link**;
   - os números (preço, vendas e nota);
   - **3 ganchos engraçados**;
   - um **prompt pronto** para colar num chat novo do Claude e gerar um **vídeo animado curto (2.5D ou 3D)**, com gancho, demonstração do produto e o CTA "carrinho laranja + segue o perfil";
   - a legenda e as hashtags.

> ⚠️ Os números vêm do EchoTik e são **estimativas**. Confira sempre a comissão real no app do TikTok antes de adicionar o produto à vitrine.

---

## ✅ Requisitos

| O quê | Para quê | Link |
|---|---|---|
| **Claude Code** (CLI, app desktop ou extensão do VS Code) | Rodar a skill | https://claude.com/claude-code |
| **Extensão Claude in Chrome** | O Claude abrir o EchoTik no seu navegador | https://claude.ai/chrome |
| **Conta grátis no EchoTik** (logada no Chrome) | Ranking de mais vendidos do TikTok Shop | https://echotik.live |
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
