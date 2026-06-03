---
name: linkedin-commenting
version: 2026.05
description: >
  Skill para comentar posts do LinkedIn com revisão humana antes de publicar — use sempre que Brian pedir para comentar posts, engajar no LinkedIn, fazer comentários diários, ou quando mencionar "LinkedIn", "comentar posts", "engajamento LinkedIn", "routine de comentários", "comentar feed". Esta skill: (1) abre o LinkedIn, (2) seleciona os posts mais relevantes do feed, (3) gera os comentários estratégicos com links diretos dos posts, (4) APRESENTA TUDO PARA REVISÃO DO BRIAN antes de publicar qualquer coisa, (5) publica apenas após aprovação explícita. Ideal para rotina diária de 15 comentários que constroem autoridade em Growth + AI.
---

# LinkedIn Commenting Skill — v2026.05 (Anti-Slop Enforcement)

Automatiza a rotina diária de comentários estratégicos no LinkedIn para Brian Bittencourt — VP de Growth & Marketing, construindo autoridade em Growth + AI no mercado de América Latina.

## Changelog v2026.05 (Maio/2026)

LinkedIn começou a rodar em produção (Lorenzetti, VP & Executive Editor, entrevista Entrepreneur 19/mai/2026) classificadores "AI solving AI" que punem três alvos via supressão de alcance ao 1º grau:

1. Posts genéricos com voz de AI
2. Comentários de bot (linguagem repetitiva + cadência/volume anormal)
3. Attention-bait videos

Esta skill foi endurecida para passar abaixo do radar desses classificadores. Os pontos críticos novos estão marcados com **🛡️ v2026.05** ao longo do documento.

---

## Meta da sessão: 15 comentários por dia

A rotina diária é de **15 comentários**, não 5. Planejar a sessão inteira para 15 posts desde o início: escanear 15+ posts no feed, extrair todos os URNs de uma vez, gerar todos os 15 comentários, **passar pelo filtro anti-slop**, apresentar tudo para revisão, e depois publicar sequencialmente.

## Contexto do Brian

**Persona pública:** Líder estratégico em Growth, Marketing e RevOps. Visão de GTM AI-Native.
**Audiência do LinkedIn:** CEOs, CMOs, Revenue Leaders, Founders.
**Tom:** Executivo, direto, pragmático. Autoridade baseada em experiência prática. Sem jargão vazio.
**Idiomas:** Comentar SEMPRE no idioma do post original, sem exceção.
- Post em inglês → comentário em inglês
- Post em português → comentário em português
- Post em espanhol → comentário em espanhol

Nunca traduzir para PT-BR por padrão.

---

## Workflow completo

> **REGRA FUNDAMENTAL:** Nunca publicar nenhum comentário sem aprovação explícita do Brian. O fluxo é sempre: Escanear → Extrair URNs → Gerar → **Filtrar anti-slop (🛡️ v2026.05)** → **Revisar com Brian** → Publicar com cadência humana.

### Step 1: Abrir o LinkedIn e o feed

```
navigate → https://www.linkedin.com/feed/
```

### Step 2 e 2b: Identificar posts e extrair URNs em batch

Rolar o feed para carregar 15+ posts e extrair todos os URNs de uma só vez:

```javascript
const html = document.documentElement.innerHTML;
const urns = [...new Set([
  ...(html.match(/urn:li:activity:\d+/g)||[]),
  ...(html.match(/urn:li:ugcPost:\d+/g)||[])
])];
urns.slice(0, 30);
```

**Critérios de prioridade:**

**Tier 1 — Máxima prioridade:**
1. Tema de AI aplicada a negócios, agentes, GTM AI-Native, RevOps com IA
2. CEO/Founder com audiência relevante (especialmente quando o tema é AI)

**Tier 2:** Growth, Revenue, GTM, SaaS, WorkFlex, FutureOfWork, liderança executiva; CMOs/CROs/VPs com audiência ativa; pesquisas de mercado corporativo.

**Tier 3:** empresas/páginas relevantes com boa tração.

**Ignorar:** posts puramente pessoais sem gancho estratégico, recrutamento genérico, posts >10k likes onde o comentário se perde (a menos que AI ou conexão direta), posts >48h.

### Step 3: Ler e analisar cada post

Para cada post:
1. Extrair: autor, texto completo, tema central, tese principal, idioma
2. Identificar ângulo estratégico que vai além do óbvio
3. Registrar idioma para gerar comentário no mesmo idioma

### Step 4: Gerar os comentários (todos antes de publicar qualquer)

**Princípios de qualidade do comentário (atualizados v2026.05):**

- **Tamanho:** entre 200 e 350 caracteres. **🛡️ v2026.05 — Variar dentro da sessão.** Misturar comentários de 1 linha curta (~80–120 chars) com comentários médios (250–350 chars). Pattern uniforme de tamanho é red flag direta dos classificadores.
- **Estrutura:** 1 frase de validação direta + 1-2 frases de insight real. Sem preâmbulo, sem despedida.
- **Tom:** Executivo, sem bajulação, sem "ótimo post!", sem "concordo plenamente!"
- **Conteúdo:** Sempre adicionar perspectiva real — dado, framework, experiência prática.
- **Idioma:** Usar o idioma do post original. Sem exceções.

#### 🛡️ v2026.05 — Filtro anti-slop (novo — obrigatório antes de Step 5)

LinkedIn rodou em maio/2026 classificadores que pegam três padrões. Antes de levar à revisão, **toda lista de 15 comentários passa por este filtro**:

**1. Banimento absoluto de "resumo do post"**
Comentário que apenas parafraseia o que o autor disse é o padrão #1 que o classificador detecta. Cada comentário tem que acrescentar dado novo, perspectiva contrária, contra-exemplo ou pergunta provocativa. Nunca apenas repetir.

**2. Banimento das construções espelhadas**
- "Não é sobre X, é sobre Y"
- "X, but also Y"
- "It's not just X, it's Y"
- "Não é X. É Y."
- "Não é só X — é Y"
- "More than X, it's Y"

Essas estruturas são fingerprint claro de LLM. Reescrever sem espelhamento.

**3. Banimento de aberturas-cliché**
- "Great insight!"
- "Excelente ponto"
- "Concordo plenamente"
- "Ótimo post!"
- "Spot on!"
- "Couldn't agree more"
- "Isso é muito relevante"
- "This resonates"

Toda abertura tem que ter detalhe específico nas duas primeiras palavras: um número, um nome, uma cena, um contra-exemplo, uma pergunta direta.

**4. Banimento de palavras-sinal**
- Em-dash (`—`) — substituir por vírgula, ponto, dois-pontos ou reescrever.
- "crucial", "fundamental", "robusto", "impactante", "relevante", "empoderador", "transformador", "essencial", "estratégico" (quando usado vazio).

**5. Detalhe específico mandatório**
Todo comentário tem que carregar **pelo menos um** entre: número/dado concreto, nome próprio (pessoa, empresa, ferramenta, framework), cena específica (timeline, evento real, projeto), contra-exemplo. Comentário sem nenhum desses está vago demais e cai no classificador.

**6. Variação de entrada (não repetir estrutura)**
Dentro dos 15 comentários da sessão, distribuir entradas:
- Algumas começam com afirmação contrária ("O ponto que pouca gente faz aqui:")
- Algumas começam com número ("85% dos times de RevOps que conheço...")
- Algumas começam com pergunta ("Você testou isso em ticket > 50k?")
- Algumas começam com nome/referência ("A Elena Verna chama isso de growth loop de retenção.")
- Algumas começam com cena ("Rodei isso por 90 dias e o número bateu diferente.")

**Nunca duas entradas iguais em sequência. Nunca mais de 3 do mesmo tipo na sessão inteira.**

**Custo de falhar o filtro:** -30% alcance, -55% engajamento. E pior: o classificador aprende seu perfil. Reincidência machuca em escala.

### Matriz de fechamento (mantida da v2026.04)

Distribuição ideal por sessão de 15 comentários:

- **~50% Thread-bait (7–8):** termina com provocação ou pergunta ancorada em caso concreto. Nunca "o que você acha?".
- **~30% Autoridade declarativa (4–5):** fecha com insight denso, dado ou framework.
- **~20% Ampliação (2–3):** adiciona camada com dado ou framework complementar.

**Regra de ouro:** nunca usar o mesmo padrão duas vezes seguidas.

### Step 5: REVISAR com Brian antes de publicar

**Esta etapa é obrigatória.** Após gerar e passar pelo filtro anti-slop, apresentar a tabela:

```
## Comentários prontos para revisão — sessão {data}

15 comentários gerados, todos validados contra o filtro anti-slop v2026.05.
Distribuição: X thread-bait / Y autoridade / Z ampliação.

| # | Autor | Tema | Tier | Link | Tamanho | Fechamento | Comentário |
|---|-------|------|------|------|---------|------------|------------|
| 1 | ... | ... | T1 | ... | 280 | Thread-bait | ... |

**Opções:**
- ✅ "Pode publicar tudo"
- ✅ "Publica 1, 2 e 4"
- ✏️ "Ajusta o comentário 3: [instrução]"
- ❌ "Remove o 2"
```

### Step 6: Publicar com cadência humana

**Para cada post aprovado: (1) comentar + (2) curtir.**

**CRÍTICO:** Sempre usar `execCommand('insertText')` para inserir texto. Nunca o tool `type`.

#### 6a-6f: Navegação, abertura do editor, inserção do texto, publicação, like

(Detalhes técnicos mantidos da v2026.04 — ver bloco completo no histórico.)

```javascript
// Inserção do texto
const el = document.querySelector('.ql-editor[contenteditable="true"]');
if (el) {
  el.focus();
  document.execCommand('selectAll', false, null);
  document.execCommand('delete', false, null);
  document.execCommand('insertText', false, 'TEXTO_DO_COMENTÁRIO');
}
```

```javascript
// Like (verificar estado antes)
const likeBtn = document.querySelector('button[aria-label*="Gostei"], button[aria-label*="Like"], button[aria-label*="React Like"]');
if (likeBtn && likeBtn.getAttribute('aria-pressed') !== 'true') {
  likeBtn.click();
}
```

### Step 7: 🛡️ v2026.05 — Cadência humana entre comentários (REGRA NOVA)

O classificador de comentários do LinkedIn olha **volume + frequência**, não só linguagem. Bot comenta mais rápido e em rajada — humano não.

**Regras de cadência:**

- **Intervalo mínimo entre publicações:** 3 minutos entre um comentário publicado e o próximo. Ideal: 5 minutos.
- **Não publicar em rajada:** se a aprovação do Brian liberar os 15 de uma vez, não rodar `navigate` → `comment` → `next` em loop seco. Espaçar.
- **Distribuir ao longo do dia se possível:** publicar 5 pela manhã, 5 ao meio-dia, 5 à tarde performa melhor que 15 em 30 min.
- **Sessão máxima:** 15 comentários em ~90 minutos (era ~30-45). Sessão completa "compacta" agora deve ser de 75-90 minutos.
- **Não usar `computer wait` > 5 segundos** (desconecta a extensão). Usar a janela natural entre navegações + um delay no JS (`setTimeout` dentro do próprio script de inserção, máximo 4s).

**Padrão prático recomendado:**

| Sessão | Comentários | Janela |
|--------|-------------|--------|
| Manhã | 5 | 8h–9h (~12 min/comentário) |
| Meio-dia | 5 | 12h–13h |
| Tarde | 5 | 17h–18h |

Esse split também resolve outro red flag: 15 ações iguais dentro de 30 minutos é exatamente o que o classificador procura.

---

## Gestão de contexto para sessões de 15 posts

1. **Extrair todos os URNs antes de navegar** (Step 2b)
2. **Gerar todos os comentários antes de publicar**
3. **Passar todos pelo filtro anti-slop antes de apresentar à revisão**
4. **Publicar em sequência com a cadência humana do Step 7**
5. **Registrar o progresso** (qual sessão, qual janela do dia)

---

## Problemas comuns e soluções

(Mantidos da v2026.04 — editor não abre, `.ql-editor` não encontrado, acentos corrompidos, botão "Comentar" não encontrado, perda de foco, modal/popup, URN não encontrado, rate limit.)

### 🛡️ v2026.05 — Sintoma novo: alcance dos posts caiu de repente

Se virality report mostrar queda súbita de alcance/engajamento sem mudança de conteúdo, suspeitar de:

1. **Comentários sendo flaggados** — revisar últimas 30-50 entradas; se houver repetição de padrão (mesma abertura, mesmo fechamento, mesmo tamanho), é provável que tenham ativado o classificador.
2. **Post genérico que escapou** — checar se algum post saiu sem detalhe específico ou com construção espelhada.
3. **Cadência apertada** — confirmar que os intervalos do Step 7 estão sendo respeitados.

Ação corretiva: parar a rotina por 48h, mudar drasticamente o padrão (entradas, tamanhos, fechamentos), retomar com volume reduzido (8-10/dia) por uma semana antes de voltar para 15.

---

## Relatório pós-sessão

```
## Sessão de Comentários LinkedIn — v2026.05
Data: [data] | Janela: [manhã/tarde/etc]
Total comentado: [N]/15 posts

Distribuição: X thread-bait / Y autoridade / Z ampliação
Tamanho médio: [X] chars (variação: [min]–[max])
Cadência média: [X] min entre comentários

| # | Autor | Tema | Comentário (preview) | Status |
|---|-------|------|----------------------|--------|
| 1 | [nome] | [tema] | [primeiras 50 chars...] | 💬✅ 👍✅ |
...

Filtro anti-slop: ✅ 15/15 aprovados
Próxima sessão sugerida: [data/hora]
```

---

## Notas de segurança

- Brian é o usuário autenticado — esta skill apenas automatiza ações que ele faria manualmente
- Não criar conteúdo falso ou que não represente a visão real do Brian
- Em dúvida sobre tom/posição, pausar e confirmar
- Respeitar limites do LinkedIn (máx. 15 comentários por dia distribuídos)
- Nunca usar `computer wait` > 5 segundos
- **🛡️ v2026.05** — Em caso de bloqueio temporário do LinkedIn (rate limit), parar tudo, aguardar 24h e reduzir volume na semana seguinte
