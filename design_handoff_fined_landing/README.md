# Handoff: Landing Page do FinEd

## Visão geral
Landing page de aquisição para o **FinEd**, um assistente de educação financeira que opera via WhatsApp e se conecta às contas do usuário pelo Open Finance. O objetivo da página é **construir confiança** e levar o visitante a **iniciar uma conversa no WhatsApp por iniciativa própria** (CTA principal). A narrativa é de **educação com crescimento tranquilo** ("o seu dinheiro cresce quando você entende"), com tom **calmo, acolhedor, conversacional e sem julgamento**.

Pontos não-negociáveis do produto que a página comunica:
- O FinEd é uma **marca independente** — a página **nunca menciona a Brucken** nem qualquer produto de crédito.
- **Não vende dados** e **não é/oferece crédito**.
- A conexão de dados é via **Open Finance regulado pelo Banco Central** (vê transações, nunca login/senha) e em conformidade com a **LGPD**.
- A iniciativa é sempre do usuário; o produto **nunca envia mensagem não solicitada**.

## Qual versão implementar
O arquivo de design (`FinEd Landing.dc.html`) contém várias explorações organizadas em "turns". **A versão canônica a implementar é a `3a` — "Crescimento sereno + conversacional"** (paleta verde-sálvia, herói com mockup de conversa de WhatsApp). Os demais turns (1b terrosa; 2a/2b/2c explorações de identidade) são histórico e **não devem ser implementados**. Há também a versão **mobile (`4a`)**, que é a mesma 3a adaptada para 390px — use-a como referência do comportamento responsivo.

## Sobre os arquivos de design
O `.dc.html` é uma **referência de design em HTML** — um protótipo que mostra aparência e comportamento pretendidos, **não código de produção para copiar**. A tarefa é **recriar o design 3a no codebase de destino** (recomendado: **Next.js + React** para boa performance/SEO em landing page), usando os componentes, padrões e libs já estabelecidos. Toda a estilização no protótipo é **inline**, propositalmente, para expor os valores exatos.

> Observação técnica: o `.dc.html` usa um runtime próprio (tag `<x-dc>`, `support.js`) e traz várias telas empilhadas num canvas de revisão (badges "3a", "4a", etc.). **Ignore o wrapper, os badges e as telas que não sejam a 3a/4a.**

## Fidelidade
**Alta fidelidade.** Cores, tipografia, espaçamentos e copy são finais. Os únicos elementos "de protótipo" são o QR code (gerado em runtime por lib) e o número de WhatsApp (já é o número real).

---

## Estrutura da página (3a — desktop)
Página única, container central **1240px**, empilhada verticalmente. Deve ser **responsiva** (ver seção Mobile). Ordem das seções:

### 1. Top bar
`display:flex; align-items:center; justify-content:space-between; padding:24px 72px;` fundo `#eef2ea`, borda inferior `1px solid #e2e7dd`.
- Wordmark **"FinEd"** — "Ed" em verde `#4f7a5f`. Fonte **Bricolage Grotesque** 700, `font-size:24px; letter-spacing:-0.02em`.
- Links "Como funciona", "Por que confiar" (`#5f6e64`, 14.5px, 500) + botão CTA verde "Começar no WhatsApp".

### 2. Hero
Grid 2 colunas iguais (`gap:56px; padding:76px 72px;`), fundo `#eef2ea`.
- **Esquerda (texto):**
  - Pill "Um passo de cada vez" — `background:#e0e9dc; color:#3d6049; font-size:13px; font-weight:600; padding:7px 14px; border-radius:999px`.
  - H1: **"O seu dinheiro cresce quando você entende."** — Bricolage Grotesque 700, `font-size:54px; line-height:1.04; letter-spacing:-0.03em; text-wrap:balance`.
  - Parágrafo: "Converse como quem fala com alguém de confiança. O FinEd responde com os seus dados reais — sem julgamento, sem jargão, no seu ritmo." (19px, `line-height:1.6; color:#4c5a51; max-width:440px`).
  - Botão CTA primário verde "Começar no WhatsApp →".
  - Microcopy: "Você começa a conversa. Nunca o contrário." (14px, `#7d8a80`).
- **Direita (mockup de chat WhatsApp):** container `background:#e4ede2; border-radius:24px; padding:24px 20px; display:flex; flex-direction:column; gap:12px;` + sombra `0 24px 50px -34px rgba(34,48,42,0.5)`.
  - Bolhas **recebidas** (FinEd, à esquerda): `background:#fff; border-radius:16px; border-top-left-radius:5px; padding:13px 16px; font-size:15.5px; color:#2f3d34;` sombra `0 1px 2px rgba(34,48,42,0.06)`.
  - Bolha **enviada** (usuário, à direita): `background:#cddcc4; border-radius:16px; border-top-right-radius:5px; color:#35402f;`.
  - Sequência exata:
    1. FinEd: "Oi! Eu sou o FinEd. Quando você quiser, posso te mostrar pra onde foi o seu dinheiro este mês — com os seus dados reais, sem digitar nada."
    2. Usuário: "quanto eu gastei com delivery esse mês?"
    3. FinEd: "Você gastou **R$ 420** com delivery em junho — cerca de 18% acima da sua média. Mas olha só: no geral você **guardou R$ 320 a mais** que no mês passado. 🌱"
    4. FinEd: "Achei também uma assinatura de **R$ 34,90** sem uso há 5 meses. Quer ver onde mais dá pra respirar?"
  - (Trechos **negrito** = `font-weight:600`. O emoji 🌱 faz parte da copy — reforça a metáfora de crescimento.)

### 3. Trust strip
`display:flex; justify-content:center; gap:44px; flex-wrap:wrap; padding:24px 72px;` fundo `#f6f7f3`, bordas `1px solid #e2e7dd`. Três itens separados por bullet `•` (`#b8c4b2`), texto 15px/500 `#5f6e64`:
- "Conexão regulada pelo Banco Central" · "Não vendemos os seus dados" · "Não é crédito"

### 4. Como funciona (timeline vertical)
`padding:84px 72px;`. H2 "Como funciona" (Bricolage 700, 36px, `letter-spacing:-0.025em`).
- Timeline vertical: cada passo é grid `64px 1fr`, linha `border-left:2px solid #d3ddcc` (transparente no último), `margin-left:18px; padding-left:34px; position:relative`.
- Marcador: círculo 36×36 `background:#4f7a5f; color:#f6f7f3; border-radius:50%;` Bricolage 700 15px, `position:absolute; left:-19px; top:0`.
- Passos (título 20px/600; corpo 16px `#4c5a51` `max-width:560px`):
  1. **Você inicia a conversa** — "Adiciona o FinEd no WhatsApp e manda a primeira mensagem. A iniciativa é sempre sua — a gente nunca aparece sem ser chamado."
  2. **Conecta as contas com um toque** — "Pelo Open Finance, regulado pelo Banco Central. Sem digitar nada e sem compartilhar a sua senha — só o histórico de transações."
  3. **Pergunta o que quiser** — "Saldo, gastos por categoria, comparação entre meses, assinaturas esquecidas. O FinEd explica com os seus números reais — e sempre te deixa decidir o próximo passo."

### 5. As nossas promessas
`padding:84px 72px;` fundo `#e4ede2`. H2 "As nossas promessas" (Bricolage 700, 36px). Subtítulo "Confiança não se pede, se mostra. Aqui está tudo, sem letra miúda." (17px, `#5f6e64`, `max-width:540px`). Grid 2×2 (`gap:20px`); card `background:#f6f7f3; border-radius:16px; padding:28px 30px;` título 18px/600, corpo 15.5px `#4c5a51`:
- **Você sabe com quem fala** — "O FinEd é uma marca independente e transparente. Nada de mensagem disfarçada do seu banco."
- **Conexão regulada, não invasiva** — "Agregador de Open Finance regulado pelo Banco Central. Vemos transações — nunca o seu login ou senha."
- **Os seus dados são seus** — "Não vendemos dados nem intermediamos crédito. Desconecte e apague tudo quando quiser, conforme a LGPD."
- **Sem julgamento** — "Nada de "você gastou demais". Números com contexto, para você crescer no seu tempo."

### 6. O que o FinEd faz — e o que não faz
`padding:84px 72px;`. H2 (Bricolage 700, 36px). Grid 2 colunas (`gap:56px`):
- **"O FinEd faz"** (label uppercase 14px/600 `letter-spacing:0.12em` verde `#4f7a5f`): lista com check `✓` (`#4f7a5f`, 18px/700), itens 16px `#2f3d34`:
  - "Mostra para onde vai o seu dinheiro, com os seus dados reais"
  - "Explica o que está acontecendo, sem jargão"
  - "Aponta assinaturas esquecidas e mudanças no mês"
  - "Responde quando você pergunta — no seu tempo"
- **"O FinEd não faz"** em card `background:#eef2ea; border-radius:18px; padding:34px 36px;` (label verde escuro `#3d6049`): lista com `✕` (cor tan `#a08b5f`), itens 16px `#4c5a51`:
  - "Não vende os seus dados" · "Não oferece nem recomenda crédito" · "Não manda mensagem sem você pedir" · "Não te julga pelos seus gastos"

### 7. CTA final + QR code
`padding:88px 72px;` fundo `#e0e9dc`. Grid `1.2fr 0.8fr; gap:56px; align-items:center`.
- Esquerda: H2 "A primeira conversa começa quando você quiser." (Bricolage 700, 42px, `line-height:1.08; letter-spacing:-0.03em; text-wrap:balance`) + parágrafo "Sem custo para começar e sem cobrança disfarçada. Você manda a primeira mensagem — o FinEd caminha com você a partir daí, no seu ritmo." (18px, `#4c5a51`, `max-width:440px`) + botão CTA verde.
- Direita: card `background:#f6f7f3; border-radius:20px; padding:30px;` centralizado, QR code **168×168** (dark `#22302a`, light `#f6f7f3`) + legenda "Aponte a câmera do seu celular para começar" (14px/500, `#5f6e64`).

### 8. Footer
`padding:30px 72px;` fundo `#22302a`, texto `#a9b6a9` 13px, `justify-content:space-between; flex-wrap:wrap`.
- Wordmark "FinEd" (Bricolage 700, 18px, "Ed" em `#8fb397`).
- "Marca independente · Open Finance regulado pelo Banco Central · Conforme a LGPD"

---

## Mobile (versão 4a — obrigatória e funcional)
Referência no protótipo: tela `4a`, largura **390px**. A landing **precisa funcionar em mobile**. Regras de adaptação (breakpoint sugerido ~768px):
- **Layout geral:** tudo em **coluna única**. Paddings de seção caem para `~36px 22px` (CTA final `40px 22px`).
- **Top bar:** logo à esquerda + botão compacto "Começar" à direita (`font-size:14px; padding:9px 16px`). Deixe **sticky** no topo (`position:sticky; top:0; z-index:5;` fundo `#eef2ea` com leve `backdrop-filter:blur(8px)` e borda inferior).
- **Hero:** empilha texto **acima**, mockup de chat **abaixo** (o chat vira largura total, dentro do bloco do hero). H1 cai para ~34px. Botão CTA **largura total** (`display:flex; justify-content:center; padding:16px; border-radius:999px`), microcopy centralizada abaixo.
- **Trust strip:** empilha em 2 linhas de texto centralizado (linha 1: "Conexão regulada pelo Banco Central"; linha 2: "Não vendemos os seus dados · Não é crédito").
- **Como funciona:** timeline single-column (marcador 32×32, `left:-17px`, `padding-left:28px`). Títulos ~17px.
- **Promessas:** cards em **1 coluna** (`flex-direction:column; gap:12px`), padding `20px 22px`.
- **Faz / não faz:** empilhado — bloco "faz" primeiro, depois o card "não faz". H2 ~24px.
- **CTA final:** empilha, centralizado, botão largura total. **Omitir o QR code no mobile** (o usuário já está no celular) — manter só o botão que abre o WhatsApp direto.
- **Footer:** coluna única, wordmark acima do texto legal.
- **Escala mobile:** H1 ~34px / H2 de seção ~24–28px / corpo 14.5–16px. Manter hit targets ≥ 44px (os botões já cumprem).

Implemente com CSS responsivo real (media queries / grid → flex column), não como uma página separada. A 4a existe só para você ver o resultado alvo em 390px.

---

## Interações & comportamento
- **CTA principal (todos os botões "Começar no WhatsApp"):** abrem o WhatsApp. Link real:
  `https://wa.me/5519998988178?text=Oi!%20Quero%20come%C3%A7ar%20no%20FinEd`
  (número: **+55 19 99898-8178**; texto pré-preenchido: "Oi! Quero começar no FinEd"). Desktop: abrir em nova aba; mobile: abre o app direto.
- **QR code (desktop):** codifica exatamente o mesmo link `wa.me`. No protótipo é gerado em runtime pela lib `qrcodejs`. Na implementação real, **gere o QR no build/server** (ex.: pacote `qrcode` no Node ou componente React de QR), cores dark `#22302a` / light `#f6f7f3`. Não depender de CDN em runtime.
- **Hover dos botões:** escurecer o verde de `#4f7a5f` para `#3d6049` (~150ms).
- **Animações:** discretas (vibe calma). Opcional: fade/slide-up sutil das seções ao entrar no viewport.
- Não há estados de loading/erro/formulário — página estática + links externos.

## State management
Nenhum. Página estática, sem data fetching. (Para medir conversão, ver Analytics.)

## Design tokens (paleta sálvia — versão 3a)

**Cores**
- Fundo papel (principal): `#f6f7f3`
- Fundo seção clara / nav / hero: `#eef2ea`
- Fundo seção média (promessas): `#e4ede2`
- Fundo CTA final: `#e0e9dc`
- Card branco: `#ffffff`
- Card verde claro (caixa "não faz"): `#eef2ea`
- Texto (ink): `#22302a`
- Texto corpo: `#4c5a51`
- Texto secundário/muted: `#5f6e64`
- Texto muted claro: `#7d8a80`
- Hairlines/bordas: `#e2e7dd`, `#e6ebe1`
- **Accent verde (primário):** `#4f7a5f` — hover/escuro: `#3d6049`
- Verde claro (destaques, footer "Ed", barras): `#8fb397`, `#c9dcc7`
- "✕" da lista "não faz" (tan/neutro quente): `#a08b5f`
- Bullets/decorativo: `#b8c4b2`, `#d3ddcc`
- Chat: container `#e4ede2`, bolha recebida `#ffffff`, bolha enviada `#cddcc4` (texto `#35402f`)
- Fundo escuro (footer / bezel mobile): `#22302a`

**Tipografia** (Google Fonts)
- **Headings & wordmark:** Bricolage Grotesque (400/500/600/700) — usar 700 nos títulos.
- **Corpo, UI, labels:** Hanken Grotesk (400/500/600/700).
- (As fontes Spectral / Newsreader / Manrope aparecem só em turns descartados — **ignorar**.)
- Escala desktop: H1 54px / H2 36–42px / título de card 18–20px / corpo 16–19px / labels 13–14px.
- `letter-spacing` negativo nos títulos (Bricolage: -0.02 a -0.03em); `text-wrap:balance` nos títulos grandes.

**Espaçamento**
- Padding de seção desktop: `84px 72px` (CTA final `88px 72px`; nav/footer `24–30px 72px`). Mobile: `36px 22px`.
- Gaps de grid: 20px (cards) / 56px (colunas hero e faz-não-faz).
- Container central: **1240px**.

**Border radius**
- Botões/pills: `999px`. Cards: 16–20px. Bolhas de chat: 16px (canto de origem a 5px). Frame mobile: tela 36px, bezel 46px.

**Sombras**
- Card/chat hero: `0 24px 50px -34px rgba(34,48,42,0.5)`
- Container: `0 30px 70px -40px rgba(34,48,42,0.42)`
- Bolha de chat: `0 1px 2px rgba(34,48,42,0.06)`

**Botão CTA primário (verde)** — referência:
`background:#4f7a5f; color:#f6f7f3; font-weight:600; font-size:18px; padding:17px 30px; border-radius:999px; display:inline-flex; align-items:center; gap:10px;` + seta "→" (20px); hover `background:#3d6049`. No mobile: `display:flex; justify-content:center; width:100%; padding:16px`.

## Assets
- **Fontes:** Bricolage Grotesque + Hanken Grotesk (Google Fonts). Importar via `next/font` ou `<link>`.
- **Ícones:** nenhum ícone customizado. Seta "→", checks `✓` e `✕` são caracteres de texto. **Não recriar o logo do WhatsApp** — usar só o rótulo "Começar no WhatsApp".
- **Imagens:** nenhuma imagem raster. O "herói" é o mockup de chat em HTML/CSS. O 🌱 é um emoji na copy.
- **QR code:** gerado do link `wa.me` (ver Interações). Cores dark `#22302a` / light `#f6f7f3`.
- **Logo FinEd:** não há logo oficial ainda — usar o wordmark tipográfico "Fin**Ed**" (Bricolage 700, "Ed" em `#4f7a5f`) até existir um.

## Analytics (sugestão, opcional)
Instrumentar evento de clique em cada CTA "Começar no WhatsApp" (e no scan do QR via UTM no link) para medir a taxa de ativação (clique → conversa iniciada).

## Arquivos
- `FinEd Landing.dc.html` — protótipo com todos os turns. **Implementar apenas a `3a` (desktop) + `4a` (mobile).** Toda a estilização é inline; use-a como fonte da verdade para valores exatos.
