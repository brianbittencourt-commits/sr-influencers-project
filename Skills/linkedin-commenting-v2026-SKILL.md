---
name: linkedin-commenting
description: >
  Skill para comentar posts do LinkedIn com revisão humana antes de publicar — use sempre que Brian pedir para comentar posts, engajar no LinkedIn, fazer comentários diários, ou quando mencionar "LinkedIn", "comentar posts", "engajamento LinkedIn", "routine de comentários", "comentar feed". Esta skill: (1) abre o LinkedIn, (2) seleciona os posts mais relevantes do feed, (3) gera os comentários estratégicos com links diretos dos posts, (4) APRESENTA TUDO PARA REVISÃO DO BRIAN antes de publicar qualquer coisa, (5) publica apenas após aprovação explícita. Ideal para rotina diária de 15 comentários que constroem autoridade em Growth + AI.
---

# LinkedIn Commenting Skill

Automatiza a rotina diária de comentários estratégicos no LinkedIn para Brian Bittencourt — Executivo de Growth & Marketing, construindo autoridade em Growth + AI no mercado de América Latina.

## Meta da sessão: 15 comentários por dia

A rotina diária é de **15 comentários**, não 5. Planejar a sessão inteira para 15 posts desde o início: escanear 15+ posts no feed, extrair todos os URNs de uma vez, gerar todos os 15 comentários, apresentar tudo para revisão, e depois publicar sequencialmente.

## Contexto do Brian

**Persona pública:** Líder estratégico em Growth, Marketing e RevOps. Visão de GTM AI-Native.
**Audiência do LinkedIn:** CEOs, CMOs, Revenue Leaders, Founders.
**Tom:** Executivo, direto, pragmático. Autoridade baseada em experiência prática. Sem jargão vazio.
**Idiomas:** Comentar SEMPRE no idioma do post original, sem exceção.
- Post em inglês → comentário em inglês
- Post em português → comentário em português
- Post em espanhol → comentário em espanhol

Nunca traduzir para PT-BR por padrão. Se o post mistura idiomas, usar o idioma predominante do texto principal.

---

## Workflow completo

> **REGRA FUNDAMENTAL:** Nunca publicar nenhum comentário sem aprovação explícita do Brian. O fluxo é sempre: Escanear → Extrair URNs → Gerar → **REVISAR (com links)** → Publicar.

### Step 1: Abrir o LinkedIn e o feed

Navegar para o feed e aguardar carregar completamente:
```
navigate → https://www.linkedin.com/feed/
```

Aguardar o feed carregar antes de prosseguir.

### Step 2: Identificar posts relevantes e extrair URNs em batch

Rolar o feed para carregar conteúdo suficiente e identificar 15+ posts relevantes. O objetivo é **extrair todos os URNs necessários de uma só vez** antes de navegar para qualquer post individual — isso economiza contexto e tempo.

**Critérios de prioridade:**

**Tier 1 — Máxima prioridade (comentar sempre que encontrar):**

1. **Tema de AI** — Posts sobre IA aplicada a negócios, agentes, automação, GTM AI-Native, RevOps com IA, LLMs em produto, adoção de IA em empresas. Esta é a área de profundidade real do Brian. Um comentário seu aqui tem autoridade genuína e potencial de viralizar no nicho certo.

2. **CEO ou Founder com audiência relevante** — Posts de CEOs, Co-Founders ou Founders de empresas com tração (especialmente tech, SaaS, RH, inovação, Growth). O comentário do Brian fica exposto para toda a rede do autor. Em posts de líderes com 5k+ seguidores, um comentário de qualidade gera visibilidade desproporcional.

**Ideal:** post de CEO/Founder falando sobre AI — máximo retorno de exposição + relevância temática.

**Tier 2 — Alta prioridade:**
- Posts sobre: Growth, Revenue, GTM, SaaS, WorkFlex, FutureOfWork, liderança executiva
- CMOs, CROs, VPs com audiência ativa
- Pesquisas e dados sobre mercado corporativo, produtividade, transformação digital
- Conexões próximas e stakeholders importantes do Brian

**Tier 3 — Média prioridade:**
- Posts de empresas/páginas relevantes com boa tração no tema

**Ignorar:**
- Posts puramente pessoais/emocionais sem gancho estratégico
- Posts de recrutamento genérico
- Posts muito virais (10k+ likes) onde o comentário se perde no volume — a menos que o tema seja central para AI ou o autor seja conexão direta
- Posts com data > 48h (janela de engajamento passa)

### Step 2b: Extração batch de URNs do feed (IMPORTANTE)

Antes de navegar para posts individuais, extrair os URNs diretamente do HTML do feed. Isso evita múltiplas navegações desnecessárias:

```javascript
// Rolar o feed para carregar mais posts
// Depois extrair todos os URNs disponíveis
const html = document.documentElement.innerHTML;
const urns = [...new Set([
  ...(html.match(/urn:li:activity:\d+/g)||[]),
  ...(html.match(/urn:li:ugcPost:\d+/g)||[])
])];
// Retorna array de URNs; os primeiros são os mais recentes
urns.slice(0, 30); // pegar os 30 primeiros para ter folga
```

Se o feed tiver URNs suficientes, usar diretamente para construir as URLs dos posts:
- `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`

Se o feed não retornar URNs suficientes (LinkedIn às vezes não os expõe no feed), usar o método de navegação por perfil do autor (Step 3b alternativo abaixo).

### Step 3: Ler e analisar cada post selecionado

Para cada post (navegar para a URL `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`):
1. Extrair: **autor** (nome + cargo + empresa), **texto completo**, **tema central**, **tese principal**, **idioma do post**
2. Identificar o ângulo estratégico: qual insight Brian pode adicionar que vai além do óbvio?
3. Registrar o idioma do post — o comentário será gerado no mesmo idioma

### Step 3b: Extrair link direto via página de atividade (método alternativo)

Usar quando os URNs não estão disponíveis no feed HTML. Para cada autor:

```javascript
// 1. Buscar o perfil do autor
// https://www.linkedin.com/search/results/people/?keywords={Nome+Autor}
// Extrair o slug do perfil: linkedin.com/in/{slug}/

// 2. Navegar para as atividades do autor
// https://www.linkedin.com/in/{slug}/recent-activity/all/

// 3. Extrair URNs da página
const html = document.documentElement.innerHTML;
const urns = [...new Set([
  ...(html.match(/urn:li:activity:\d+/g)||[]),
  ...(html.match(/urn:li:ugcPost:\d+/g)||[])
])];
// URNs aparecem do mais recente ao mais antigo

// 4. URL final do post
// https://www.linkedin.com/feed/update/urn:li:activity:{ID}/
```

**Fluxo para cada autor:**
1. Search: `https://www.linkedin.com/search/results/people/?keywords={Nome}`
2. Extrair slug via `querySelectorAll('a[href*="/in/"]')`
3. Navegar para `https://www.linkedin.com/in/{slug}/recent-activity/all/`
4. Extrair URNs com o regex acima
5. Navegar para o primeiro URN e verificar conteúdo via `document.body.innerText`
6. Se não bater com o post do feed, tentar o segundo ou terceiro URN
7. URL final: `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`

**Dica:** Posts com mais de 24h geralmente não são o primeiro URN. Para posts de 2-4 dias, pode ser necessário verificar 2-3 URNs antes de confirmar.

### Step 4: Gerar os comentários (todos antes de publicar qualquer)

**Princípios de qualidade do comentário:**

- **Tamanho:** 200-350 caracteres no total (NÃO palavras — caracteres). Equivale a 2-3 frases curtas e densas.
- **Estrutura:** 1 frase de validação direta + 1-2 frases de insight real. Sem preâmbulo, sem despedida.
- **Tom:** Executivo, sem bajulação, sem "ótimo post!", sem "concordo plenamente!"
- **Conteúdo:** Sempre adicionar perspectiva real — dado, framework, experiência prática de Growth/GTM
- **Idioma:** Usar o idioma do post original. Post em inglês = comentário em inglês. Sem exceções.
- **PROIBIDO (sinais de AI que destroem credibilidade):**
  > Custo real em 2026 (van der Blom, 50M+ posts): AI detectada = **-30% alcance, -55% engajamento**. Isso não é margem de erro, é punição algorítmica. Todo comentário passa por filtro de humanização antes de publicar.
  - Em-dash / travessão (—) — nunca usar, substitua por vírgula, dois-pontos ou reescreva a frase
  - Listas com "→" ou "•" dentro do comentário
  - Estruturas simétricas demais ("não é X, é Y" repetido várias vezes)
  - Palavras como "crucial", "fundamental", "robusto", "impactante", "relevante", "empoderador", "transformador"
  - Abertura genérica: "Great insight!", "Excelente ponto", "Concordo plenamente"
  - Fechamento neutro: "Obrigado por compartilhar", "Vale a reflexão"
  - Qualquer frase que pareça saída de template
- **COM:** acentos corretos no idioma nativo, voz ativa, frases com ritmo variado, ponto de vista opinionado

### Matriz de fechamento (padrão algoritmo 2026)

Contexto: comentários que geram **thread têm +240% alcance** (van der Blom, 2025). Mas se todo comentário vira "e você, o que acha?", vira fórmula e perde densidade. Distribuição ideal por sessão de 15 comentários:

- **~50% — Thread-bait (7–8 comentários):** termina com provocação específica ou pergunta ancorada em caso concreto. A pergunta NUNCA é "o que você acha?" — é algo que força o autor (ou outro comentarista) a voltar com dado.
  - "Já vi esse padrão em SaaS B2B com ticket > $50k. Você vê o mesmo em self-serve?"
  - "Meu time rodou isso por 90 dias e o número bateu diferente. Qual tua leitura quando o CAC payback passa de 18 meses?"
  - "Faz sentido em enterprise. Em PLG puro você ajustaria qual variável primeiro?"

- **~30% — Autoridade declarativa (4–5 comentários):** fecha o argumento com insight denso, dado ou framework. Não abre thread, mas posiciona Brian como voz de referência.
  - Exemplo: "O problema nunca foi acesso à tecnologia. É o que vem antes: dado estruturado, problema bem formulado e alguém com autoridade para agir no output. A maioria compra a ferramenta antes de ter a pergunta certa."

- **~20% — Ampliação (2–3 comentários):** adiciona camada à ideia do autor com dado novo ou framework complementar. Nem abre nem fecha — conecta e expande.
  - Exemplo: "Isso bate com o que a Elena Verna chama de 'growth loops de retenção'. O corolário pouco discutido é que a mesma alavanca que retém também comprime CAC no mesmo ciclo."

**Regra de ouro:** nunca usar o mesmo padrão duas vezes seguidas na mesma sessão. Variação dos três formatos = autenticidade de voz humana.

**Template mental (não copiar literalmente):**
```
[1 frase direta que valida ou amplia a tese — sem elogio vazio]
[1-2 frases de insight real: dado, framework, implicação prática]
```

**Exemplo PT-BR (~280 chars):**
"O problema nunca foi acesso à tecnologia. É o que vem antes: dado estruturado, problema bem formulado e alguém com autoridade para agir no output. A maioria compra a ferramenta antes de ter a pergunta certa."

**Exemplo EN (~260 chars):**
"This is what separates AI practitioners from AI observers. Using agents for competitive analysis is one of the highest ROI-per-hour applications in marketing right now. The gap between teams doing this and teams not will compound fast."

**Exemplos de abertura PT-BR que funcionam:**
- "A reprecificação que você descreve é justa."
- "Esse padrão aparece em toda vertical que passa por maturação acelerada."
- "Os números confirmam o que poucos querem admitir:"

**Exemplos de abertura EN que funcionam:**
- "The pattern you're describing plays out across every maturing vertical."
- "Most teams underestimate this by a wide margin."
- "The numbers confirm what few want to admit:"

**Exemplos que NÃO funcionam (qualquer idioma):**
- "Great post! I totally agree..."
- "Ótimo post! Concordo com tudo..."
- "Isso é muito relevante para todos nós..."

### Step 5: REVISAR com Brian antes de publicar

**Esta etapa é obrigatória. Nunca pular.**

Após gerar todos os 15 comentários E extrair todos os links, apresentar a tabela completa ao Brian:

```
## Comentários prontos para revisão

Gerei os comentários para [N] posts. Revise antes de publicar:

| # | Autor | Tema | Link do post | Comentário completo |
|---|-------|------|--------------|---------------------|
| 1 | [nome] | [tema] | [URL direta do post] | [texto completo do comentário] |
| 2 | ... | ... | ... | ... |

**Opções:**
- ✅ "Pode publicar tudo" — publica todos
- ✅ "Publica 1, 2 e 4" — publica selecionados
- ✏️ "Ajusta o comentário 3: [instrução]" — editar e republicar para aprovação
- ❌ "Remove o 2" — descartar aquele post

Aguardando sua aprovação.
```

Aguardar resposta explícita do Brian antes de qualquer publicação.

### Step 6: Publicar os comentários aprovados e curtir o post

**Padrão: para cada post aprovado, a sequência é sempre (1) comentar + (2) curtir.**

**CRÍTICO: Usar sempre `execCommand('insertText')` para inserir texto, NUNCA o `type` tool diretamente.** O `type` tool corrompe caracteres acentuados (ã, é, ç, etc.). O `execCommand` garante UTF-8 correto.

#### 6a. Navegar para o post

Usar o link direto extraído no Step 2b/3b:
```
navigate("https://www.linkedin.com/feed/update/urn:li:activity:{ID}/")
```

Após navegar, **aguardar 3 segundos** para o post carregar (único wait explícito permitido).

#### 6b. Rolar até a barra de ações do post

Rolar 8 ticks para baixo para revelar o botão "Comentar":
```
scroll: direction=down, scroll_amount=8
```

Isso é necessário porque o LinkedIn renderiza o feed com a barra de ações fora da viewport inicial.

#### 6c. Abrir o campo de comentário

Clicar no placeholder de texto do campo de comentário (onde está escrito "Adicione um comentário..." ou similar). Usar `find` para localizar:
```
find("Add a comment placeholder" ou "Adicione um comentário")
→ click no ref encontrado
```

Aguardar o editor Quill expandir (o placeholder desaparece e surge o editor ativo).

#### 6d. Inserir o texto com acentos (seletor crítico)

O seletor correto e confiável para o editor do LinkedIn é `.ql-editor[contenteditable="true"]`, **não** `div[role="textbox"]` (que é inconsistente e frequentemente não encontrado).

```javascript
// Focar, limpar e inserir o texto
const el = document.querySelector('.ql-editor[contenteditable="true"]');
if (el) {
  el.focus();
  document.execCommand('selectAll', false, null);
  document.execCommand('delete', false, null);
  document.execCommand('insertText', false, 'TEXTO_DO_COMENTÁRIO_AQUI');
  el.innerText.length + ' chars inserted';
} else {
  'editor not found — verificar se o campo foi aberto';
}
```

**Verificar** que o texto apareceu corretamente (tirar screenshot para confirmar).

#### 6e. Revelar e clicar no botão "Comentar"

Após inserir o texto, o botão "Comentar" fica abaixo do editor e pode estar fora da viewport. Rolar mais 3 ticks para baixo:
```
scroll: direction=down, scroll_amount=3
```

Depois usar `find` para localizar e clicar no botão de submit:
```
find("Comentar button" ou "Post comment button" ou "Comment submit")
→ click no ref encontrado
```

**NÃO usar Tab+Enter para submeter** — essa abordagem é inconsistente no LinkedIn e pode não funcionar em todos os contextos.

#### 6f. Verificar publicação

Tirar screenshot para confirmar que:
- O editor fechou (ou voltou ao estado inicial com o placeholder)
- O comentário aparece na seção de comentários do post
- Não há mensagens de erro

#### 6g. Curtir o post (Gostei)

Imediatamente após confirmar o comentário publicado, curtir o post:

```javascript
// Verificar estado e curtir (não descurtir se já estava curtido)
const likeBtn = document.querySelector('button[aria-label*="Gostei"], button[aria-label*="Like"], button[aria-label*="React Like"]');
if (likeBtn) {
  const isActive = likeBtn.getAttribute('aria-pressed') === 'true' || 
                   likeBtn.classList.contains('active') ||
                   likeBtn.querySelector('[fill]')?.getAttribute('fill') !== 'none';
  if (!isActive) {
    likeBtn.click();
    'liked';
  } else {
    'already liked — skipping';
  }
} else {
  'like button not found';
}
```

Ou via `find`:
```
find("Gostei button" ou "Like button")
→ verificar se já está ativo antes de clicar
→ click apenas se não estiver ativo
```

Tirar screenshot para confirmar que o like foi registrado antes de avançar para o próximo post.

### Step 7: Intervalo entre comentários

**NUNCA usar `computer wait` com duração acima de 5 segundos — isso desconecta a extensão Claude in Chrome imediatamente.**

O intervalo natural entre posts já é suficiente: a sequência de `navigate` + wait 3s + scroll + click + execCommand + screenshot soma ~15-20 segundos de atividade real por post, tempo adequado para comportamento humano sem risco de rate limiting.

**Para 15 comentários:** a sessão completa leva ~30-45 minutos de trabalho sequencial, o que é dentro dos limites do LinkedIn (máx. recomendado: 15 comentários/hora).

**Regra prática:** Após publicar e curtir um post, navegar diretamente para o próximo sem `wait` explícito adicional.

---

## Gestão de contexto para sessões de 15 posts

Sessões com 15 posts são longas. Para evitar perda de contexto ou truncamento:

1. **Extrair todos os URNs antes de navegar** (Step 2b): guardar a lista completa de 15 URNs + informações dos posts na sessão antes de começar a navegar
2. **Gerar todos os comentários antes de publicar**: ter os 15 comentários prontos na tabela de revisão antes de iniciar qualquer publicação
3. **Publicar em sequência sem retrocessos**: uma vez aprovados, publicar post 1 → 2 → 3 → ... → 15 sem voltar ao feed
4. **Registrar o progresso**: manter mentalmente (ou em comentário intermediário) quais posts foram publicados para não perder o fio

---

## Problemas comuns e soluções

### Editor não abre após clicar no placeholder
- Garantir que o scroll 8 ticks foi feito antes de clicar
- Rolar mais se o botão "Comentar" não estiver visível
- Tentar clicar diretamente via JavaScript: `document.querySelector('.comment-button')?.click()`

### `.ql-editor[contenteditable="true"]` não encontrado
- O campo de comentário pode não ter sido aberto corretamente
- Verificar com screenshot se o editor está visível na tela
- Tentar clicar novamente no placeholder antes de executar o execCommand
- Fallback de busca: `document.querySelectorAll('[contenteditable="true"]')` para ver todos os editores ativos

### Texto inserido sem acentos ou com caracteres corrompidos
- **Causa:** Uso do `type` tool diretamente no editor
- **Fix:** Sempre usar `document.execCommand('insertText', false, texto)`

### Botão "Comentar" não encontrado após scroll
- Rolar mais 3-5 ticks adicionais
- Usar `find` com termos em inglês também: "Post comment", "Submit comment"
- Verificar com screenshot se há modal ou overlay cobrindo o botão

### Editor perde o foco antes de submeter
- Garantir que `el.focus()` seja chamado imediatamente antes do `execCommand`
- Não executar nenhuma outra ação entre o `execCommand` e o clique no botão Comentar

### Modal/popup interfere
- Fechar modals primeiro: `document.querySelector('[aria-label="Dismiss"]')?.click()`
- Verificar com screenshot se há overlay bloqueando

### URN não encontrado via feed HTML
- Aumentar o scroll no feed antes de extrair o HTML
- Usar o método alternativo de navegação pela página de atividades do autor (Step 3b)
- Para posts muito antigos (>5d), verificar 2-3 URNs na lista de atividades

### Limite de rate (LinkedIn bloqueia temporariamente)
- Parar a sessão imediatamente
- Aguardar 10-15 minutos antes de continuar
- Reduzir para 10-12 comentários por sessão naquele dia

---

## Relatório pós-sessão

Ao final de cada sessão de comentários, apresentar ao Brian:

```
## Sessão de Comentários LinkedIn
Data: [data]
Total comentado: [N]/15 posts

| # | Autor | Tema | Comentário (preview) | Status |
|---|-------|------|----------------------|--------|
| 1 | [nome] | [tema] | [primeiras 50 chars...] | 💬✅ 👍✅ |
...

Próxima sessão sugerida: [data/hora]
```

---

## Notas de segurança

- Brian é o usuário autenticado no LinkedIn — esta skill apenas automatiza ações que ele faria manualmente
- Não criar conteúdo falso, enganoso ou que não represente a visão real do Brian
- Em caso de dúvida sobre o tom ou posição, pausar e confirmar com Brian antes de postar
- Respeitar limites de engajamento do LinkedIn (máx. 15 comentários/hora recomendado)
- Nunca usar `computer wait` acima de 5 segundos — desconecta a extensão
