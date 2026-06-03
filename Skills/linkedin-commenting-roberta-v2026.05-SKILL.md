---
name: linkedin-commenting-roberta
version: 2026.05
description: >
  Invoke para qualquer pedido de comentar, engajar ou interagir com posts no feed do LinkedIn da Roberta Vasconcellos, Co-founder e CEO da Woba. Inclui: rotina/routine de comentarios, engajamento no LinkedIn, comentar feed, comentar posts, construir autoridade via comentarios. O fluxo escaneia o feed, seleciona posts estrategicos, redige comentarios e publica apos aprovacao da Roberta. NAO usar para: curtir/like, DMs, responder comentarios em posts proprios, newsletters, Slack, ads ou apresentacoes.
---

# LinkedIn Commenting — Roberta Vasconcellos — v2026.05 (Anti-Slop Enforcement)

Automatiza a rotina diária de comentários estratégicos no LinkedIn para a Roberta Vasconcellos, Co-founder & CEO da Woba.

## Changelog v2026.05 (Maio/2026)

LinkedIn rodou em maio/2026 classificadores "AI solving AI" (Lorenzetti, VP & Executive Editor, Entrepreneur 19/mai). Para o perfil da Roberta — CEO peer entre CEOs/Founders — o risco é maior, porque a audiência dela tem sensibilidade alta a comentário que soe genérico ou automatizado. A régua nesta v2026.05 é deliberadamente mais conservadora que a do Brian.

---

## Perfil da Roberta

- **Nome:** Roberta Vasconcellos
- **Cargo:** Co-founder & CEO da Woba
- **Persona pública:** Founder que constrói em público — partilha a jornada real de liderar a maior rede de escritórios flexíveis da América Latina, com transparência sobre decisões, aprendizados e Future of Work
- **Audiência:** CEOs, Founders, investidores, líderes de RH e Facilities, ecossistema startup
- **Distribuição temática:** 60% Future of Work / Workplace, 25% Liderança e Founder, 15% LATAM tech & AI aplicada
- **Tom:** Inspirador, visionário, com base em experiência real de founder. NUNCA motivacional vazio.
- **Idioma:** comentar no idioma do post (PT-BR/EN)
- **Meta por sessão:** 15 comentários

---

## Workflow completo

> **REGRA FUNDAMENTAL:** Nunca publicar sem aprovação explícita da Roberta. Fluxo: Escanear → Extrair URNs → Gerar → **Filtrar anti-slop** → **Revisar com Roberta** → Publicar com cadência humana.

### Step 1: Abrir o feed

```
navigate → https://www.linkedin.com/feed/
```

### Step 2 e 2b: Identificar posts e extrair URNs

(Mesmo método de batch URN extraction da skill do Brian.)

**Critérios de prioridade (perfil CEO):**

**Tier 1 — Máxima prioridade:**
1. **Cliente ou prospect estratégico** — C-level (CFOs, CHROs, VPs Facilities/People/Real Estate) das listas de clientes top, clientes estratégicos e prospects wishlist da Woba. Warm-touch enterprise disfarçado de engajamento.
2. **CEO/Founder do ecossistema peer brasileiro** — outros CEOs tech (Endeavor, Forbes Under 30, séries B+). Comentário de CEO em post de CEO tem peso reciprocidade.
3. **Investidores e board members** — partners de Kaszek, Valor, e fundos relevantes.

**Tier 2 — Alta prioridade:**
- Posts sobre Real Estate, Future of Work, Workplace Strategy
- Posts de mulheres líderes (pilar "Mulher CEO")
- AI aplicada a negócios / transformação digital
- Heads e VPs de RH/People/Facilities de enterprise

**Tier 3:** mídia tech, jornalistas, eventos do setor.

**Ignorar:** pessoais sem gancho, recrutamento genérico, virais >10k onde o comentário some, posts >48h.

### Step 3: Ler e analisar

Para cada post: autor, texto, tema, tese, idioma, ângulo estratégico para a Roberta.

### Step 4: Gerar os comentários

**Princípios (voz Roberta):**

- **Tamanho:** 200-350 chars. **🛡️ v2026.05 — Variar dentro da sessão.** Misturar comentários curtos (~100 chars de afirmação seca de CEO) com médios (300+ chars com case da Woba). Pattern uniforme = red flag.
- **Estrutura:** uma colocação de CEO + uma observação real da operação da Woba ou da experiência founder.
- **Tom:** afirmativo, visionário, mas sempre ancorado em experiência real. Roberta NÃO dá conselho genérico de carreira nem fala em terceira pessoa sobre liderança.
- **Conteúdo:** prioriza dado de mercado LATAM, anecdote de operação Woba (sempre que apropriado e não-confidencial), perspectiva específica de CEO mulher founder.
- **Idioma:** o do post.

#### 🛡️ v2026.05 — Filtro anti-slop (obrigatório)

**1. Banimento de "resumo do post"** — comentário tem que acrescentar, nunca apenas parafrasear.

**2. Banimento de construções espelhadas** — "não é sobre X, é sobre Y", "more than X, it's Y" etc. Fingerprint claro de LLM.

**3. Banimento de aberturas-cliché de CEO**
- "Pure facts"
- "Great post" / "Ótimo post"
- "100%", "+1", "Couldn't agree more"
- "Como líder, eu acredito que..."
- "Inspirador!"
- "Bem dito!"
- "Vale a reflexão"

Para uma CEO, a barra é alta: cada comentário tem que provar que veio dela, não de um assistente.

**4. Banimento de palavras-sinal**
- Em-dash (`—`) — substituir.
- "crucial", "fundamental", "robusto", "impactante", "relevante", "empoderador", "transformador", "essencial".
- Específicas perfil Roberta a evitar: "jornada incrível", "construir o futuro", "inspirar pessoas", "fazer a diferença" — soam motivacionais vazios.

**5. Detalhe específico mandatório**
Cada comentário da Roberta tem que carregar uma destas evidências:
- Número de operação Woba (ex: "Operamos 1.200+ espaços em 12 países")
- Insight de aprendizado de founder (ex: "Levei 3 anos para entender que escala em marketplace não é supply, é trust")
- Referência LATAM específica (ex: "No Brasil, esse playbook esbarra em [contexto regulatório/cultural específico]")
- Nome próprio (CEO, fundo, empresa, framework)
- Cena específica de uma decisão real

**6. Variação de entrada** — distribuir nos 15:
- Algumas com afirmação CEO seca ("Acertou em cheio.")
- Algumas com número/dado LATAM ("75% dos CFOs que conversei nos últimos 6 meses...")
- Algumas com pergunta de founder a founder ("Você está vendo isso em série B também?")
- Algumas com referência específica ("Marc Andreessen escreveu sobre isso em ...")
- Algumas com cena de operação ("Quando rodamos esse experimento na Woba em 2024...")

**Nunca duas entradas iguais em sequência. Nunca mais de 3 do mesmo tipo na sessão.**

### Matriz de fechamento (50/30/20 — mantida)

- **~50% Thread-bait:** pergunta de CEO a CEO/founder, ancorada em case real
- **~30% Autoridade declarativa:** posicionamento de CEO/founder com peso
- **~20% Ampliação:** conecta o post a outro framework, dado de mercado, ou contexto LATAM

### Step 5: REVISAR com Roberta

(Tabela idêntica à da skill do Brian — todos os 15 comentários, com Tier, tamanho, fechamento e validação anti-slop antes de pedir aprovação.)

### Step 6: Publicar com cadência humana

(Detalhes técnicos idênticos: `execCommand('insertText')`, scroll 8 ticks, find botão Comentar, like com `aria-pressed` check.)

### Step 7: 🛡️ v2026.05 — Cadência humana

Para o perfil da Roberta, sugiro cadência ainda mais conservadora que a do Brian, dado o peso da audiência CEO:

| Sessão | Comentários | Janela |
|--------|-------------|--------|
| Manhã | 5–6 | 8h–10h |
| Tarde | 5–6 | 16h–18h |
| Opcional fim de tarde | 3–4 | 19h–20h |

Intervalo mínimo entre comentários: **5 minutos**. Ideal: 7–10 min.

---

## 🛡️ v2026.05 — Sintoma: alcance dos posts da Roberta caiu

Mesma lógica da skill do Brian: se virality report mostrar queda súbita, suspeitar de cadência, padrão repetido ou post genérico. Ação corretiva: parar 48h, mudar drasticamente o padrão, retomar com 8/dia por uma semana.

---

## Relatório pós-sessão

(Formato igual ao da skill do Brian, com filtro anti-slop e cadência média explicitados.)

---

## Notas de segurança

- Roberta é a usuária autenticada
- Nunca representar visão que não é dela
- Em dúvida, pausar e confirmar
- Respeitar limites de engajamento
- **🛡️ v2026.05** — peso adicional pelo tipo de audiência (CEOs sentem AI-slop muito mais rápido que outras audiências)
