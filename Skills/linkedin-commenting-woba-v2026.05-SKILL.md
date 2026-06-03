---
name: linkedin-commenting-woba
version: 2026.05
description: >
  Invoke para qualquer pedido de comentar, engajar ou interagir com posts no feed do LinkedIn. Inclui: rotina/routine de comentarios, engajamento no LinkedIn, comentar feed, comentar posts, construir autoridade via comentarios. Tambem para primeira configuracao de um executivo Woba no LinkedIn. O fluxo escaneia o feed, seleciona posts estrategicos, redige comentarios e publica apos aprovacao do usuario. NAO usar para: curtir/like, DMs, responder comentarios em posts proprios, newsletters, Slack, ads ou apresentacoes.
---

# LinkedIn Commenting Skill — Woba Executive Edition — v2026.05 (Anti-Slop Enforcement)

Automatiza a rotina diária de comentários estratégicos no LinkedIn para qualquer executivo, AE, CSM ou profissional da Woba. Perfil personalizado criado na primeira execução, reutilizado nas sessões seguintes.

## Changelog v2026.05 (Maio/2026)

Esta versão endurece a skill contra os classificadores "AI solving AI" do LinkedIn (rollout maio/2026). **Atenção especial para a operação de 20 AEs/CSMs do Social Selling OS:** quando 20 pessoas rodam a mesma skill no mesmo dia, o risco de gerar pattern detectável é maior do que para um perfil executivo solo. Esta versão inclui mitigações específicas de operação em escala.

---

## Step 0: Carregar ou criar perfil do executivo

(Onboarding via AskUserQuestion — idêntico à v2026.04. Coleta: identidade/tom, audiência, tiers, monitoramento de empresas/perfis.)

**🛡️ v2026.05 — Novidade no onboarding:**
- Operadores de Social Selling (AE/CSM) recebem meta máxima reduzida: **8 comentários/dia**, não 15. Justificativa: ao multiplicar por 20 operadores, isso já dá 160 comentários/dia sob o nome da Woba indireta. Volume coletivo importa.
- Perfis executivos (VP+) podem manter meta de 15/dia, mas com a cadência humana do Step 7.

---

## Workflow completo

> **REGRA FUNDAMENTAL:** Nunca publicar sem aprovação do operador. Fluxo: Escanear → Extrair URNs → Gerar → **Filtrar anti-slop** → **Revisar** → Publicar com cadência humana.

### Step 1, 2, 2b, 3: Idênticos à versão Brian (navegação, batch URN, leitura de posts)

### Step 4: Gerar os comentários

**Princípios universais (qualquer perfil):**

- **Tamanho:** variar entre 100 e 350 chars na sessão. Sem uniformidade.
- **Idioma:** do post original.
- **Tom:** o que estiver no perfil do operador (Step 0).
- **Conteúdo:** sempre acrescentar dado, framework ou experiência prática — nunca apenas concordar ou parafrasear.

#### 🛡️ v2026.05 — Filtro anti-slop (obrigatório, mais restritivo na operação em escala)

**1. Banimento absoluto de "resumo do post"** — padrão #1 detectado pelo classificador.

**2. Banimento de construções espelhadas** — "não é X, é Y", "more than X", "it's not just X, it's Y" etc.

**3. Banimento de aberturas-cliché**
- "Great post!", "Excelente!", "Ótimo ponto!", "Concordo plenamente"
- "Spot on", "100%", "+1"
- "Isso me lembra…" (quando não vai puxar caso real e específico)
- "Como [cargo], eu acho que…"

**4. Banimento de palavras-sinal**
- Em-dash (`—`)
- "crucial", "fundamental", "robusto", "impactante", "relevante", "empoderador", "transformador", "essencial", "estratégico" (vazio)

**5. Detalhe específico mandatório**
Toda mensagem precisa de uma destas evidências reais do operador:
- Número de operação (cliente, pipeline, métrica)
- Nome próprio (cliente, ferramenta, framework, pessoa do ecossistema)
- Cena específica de uma interação real (cliente X disse Y na call de hoje)
- Pergunta direta ancorada em case real

Operadores que não tiverem nada específico para acrescentar **não devem comentar nesse post** — escolher outro do feed.

**6. Variação de entrada** — distribuir tipos como na skill executiva.

#### 🛡️ v2026.05 — Anti-padrão da operação em escala (NOVO, específico Social Selling)

Quando 20 operadores comentam no mesmo dia, surgem três riscos sistêmicos:

**Risco A — Mesmo comentário em posts diferentes**
- Cada operador gera o próprio comentário a partir do post. Nunca usar template compartilhado.
- O Claude do operador N não pode ver os comentários gerados pelos operadores 1 a N-1, mas pode haver convergência involuntária. Por isso: variar deliberadamente a estrutura por operador (alguns saem com pergunta, outros com dado, outros com cena).

**Risco B — Múltiplos comentários da Woba no mesmo post**
- Antes de comentar, checar se outro perfil @woba.com.br já comentou (a página do post mostra os comentários). Se já tiver 2 woba lá, não comentar — vira pattern explícito.

**Risco C — Hora exata de publicação**
- Operadores que comentam às 9h em ponto, 12h em ponto, 18h em ponto geram cluster temporal detectável.
- Distribuir aleatoriamente dentro da janela: cada operador escolhe um offset de 0-29 minutos dentro da hora cheia.

### Matriz de fechamento (50/30/20 — mantida)

Igual às versões executivas.

### Step 5: REVISAR com o operador

Tabela com Tier, tamanho, fechamento, validação anti-slop. Operador aprova um a um ou em batch.

### Step 6: Publicar

Mecânica técnica idêntica (execCommand, `.ql-editor`, find botão Comentar, like com aria-pressed check).

### Step 7: 🛡️ v2026.05 — Cadência humana (perfil operador AE/CSM)

| Perfil | Meta/dia | Sessão | Intervalo entre comentários |
|--------|----------|--------|------------------------------|
| Executivo (VP+) | 15 | 3 janelas de 5/dia | 3-5 min |
| AE/CSM (Social Selling) | 8 | 2 janelas de 4/dia | 5-7 min |
| Onboarding (semana 1) | 5 | 1 janela | 7-10 min |

---

## 🛡️ v2026.05 — Operações de escala: alertas para o Brian

Como gestor da operação Social Selling OS, o Brian recebe alerta automático no relatório semanal se:

1. **Volume total Woba/dia > 200 comentários** — sinal de operação excessiva, risco de classificador da plataforma cruzar IPs/empresa.
2. **Mais de 2 operadores comentando o mesmo post no mesmo dia** — pattern detectável.
3. **Cluster temporal:** mais de 5 operadores comentando dentro da mesma janela de 15 minutos.

Esses sinais não geram bloqueio automático mas devem ser revisados na governança semanal do OS.

---

## Relatório pós-sessão

```
## Sessão de Comentários LinkedIn — v2026.05
Operador: [nome] | Perfil: [executivo/AE/CSM]
Data: [data] | Janela: [manhã/tarde]
Total: [N]/{meta} posts

Distribuição: X thread-bait / Y autoridade / Z ampliação
Tamanho médio: [X] chars (variação: [min]–[max])
Cadência média: [X] min entre comentários
Filtro anti-slop: ✅ N/N aprovados (ou ⚠️ N descartados)

| # | Autor | Tema | Comentário (preview) | Status |
| 1 | ... | ... | ... | 💬✅ 👍✅ |
```

---

## Notas de segurança

- Cada operador é o usuário autenticado no próprio perfil
- Nunca representar visão que não é do operador
- **🛡️ v2026.05** — Em operação de escala: governança coletiva é responsabilidade do Brian. Se o classificador pegar o pattern, todos os 20 perfis sofrem juntos.
