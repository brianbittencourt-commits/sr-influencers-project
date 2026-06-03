---
name: linkedin-commenting-woba
description: >
  Invoke para qualquer pedido de comentar, engajar ou interagir com posts no feed do LinkedIn. Inclui: rotina/routine de comentarios, engajamento no LinkedIn, comentar feed, comentar posts, construir autoridade via comentarios. Tambem para primeira configuracao de um executivo Woba no LinkedIn. O fluxo escaneia o feed, seleciona posts estrategicos, redige comentarios e publica apos aprovacao do usuario. NAO usar para: curtir/like, DMs, responder comentarios em posts proprios, newsletters, Slack, ads ou apresentacoes.
---

# LinkedIn Commenting Skill — Woba Executive Edition

Automatiza a rotina diária de comentários estratégicos no LinkedIn para qualquer executivo ou profissional da Woba. Funciona com perfil personalizado que é criado na primeira execução e reutilizado automaticamente nas sessões seguintes.

---

## Step 0: Carregar ou criar perfil do executivo

Antes de qualquer ação no LinkedIn, verificar se existe um perfil salvo.

### Verificar perfil existente

Procurar arquivo de perfil na pasta `profiles/` dentro do diretório desta skill:
```
linkedin-commenting-woba/profiles/{nome-slug}.md
```

Os perfis são salvos como `{nome-slug}.md` (ex: `brian-bittencourt.md`, `roberta-vasconcellos.md`).

**Se o usuário já usou a skill antes**, Claude deve reconhecer pelo nome no contexto (via user preferences ou conversa) e carregar o perfil correspondente automaticamente, confirmando: "Encontrei seu perfil de LinkedIn commenting. Bora começar?"

**Se não existir perfil**, rodar o onboarding completo (Step 0b).

### Step 0b: Onboarding — Criar perfil na primeira execução

Na primeira vez que um executivo usa a skill, fazer TODAS estas perguntas. Usar o AskUserQuestion tool para coletar as respostas de forma estruturada:

**Bloco 1 — Identidade e tom:**

1. **Nome completo e cargo atual** — Ex: "Roberta Vasconcellos, CEO da Woba"
2. **Persona pública no LinkedIn** — Como quer ser percebido? Ex: "CEO que constrói em público", "CRO data-driven focado em escala"
3. **Audiência alvo** — Quem está no feed e quem quer atrair? Ex: "CEOs, investidores, Founders", "Facilities Leaders, CFOs, CHROs"
4. **2-3 temas de autoridade** — Onde seu comentário tem peso real? Ex: "Futuro do trabalho, Liderança", "Revenue Operations, AI aplicada"
5. **Tom e estilo** — Como você fala? Escolher entre:
   - **Executivo/direto** — pragmático, sem firulas, vai ao ponto
   - **Técnico/profundo** — dados, frameworks, análises detalhadas
   - **Inspirador/visionário** — tendências, futuro, provocações
   - **Casual/autêntico** — conversa de igual, experiências pessoais
6. **Idioma** — Regra padrão recomendada: comentar no idioma do post original. Ou preferência fixa (só PT-BR, só EN)?
7. **Meta diária** — Quantos comentários por sessão? (recomendado: 10-15)

**Bloco 2 — Priorização estratégica (Tiers):**

8. **Defina seus Tiers de prioridade.** O que é máxima prioridade pra você no feed? Perguntar em três camadas:
   - **Tier 1 (comentar sempre):** Quem são as pessoas ou perfis de cargo que, se postarem, você SEMPRE quer comentar? Ex: "Clientes enterprise C-level, CEOs do ecossistema peer, investidores do board"
   - **Tier 2 (alta prioridade):** Quais temas ou tipos de perfil merecem atenção alta? Ex: "Posts sobre Real Estate, mulheres líderes, Heads de RH enterprise"
   - **Tier 3 (média prioridade):** O que vale comentar se houver espaço na sessão? Ex: "Mídia especializada, eventos do setor, empresas relevantes"

**Bloco 3 — Monitoramento de perfis e empresas:**

9. **Tem empresas específicas cujos colaboradores devem ser monitorados?** (clientes, prospects, parceiros estratégicos) — Se sim, listar as empresas-chave. Ex: "Ambev, iFood, Nubank — são clientes top ou prospects enterprise". Esses posts sobem automaticamente para Tier 1.
10. **Tem perfis individuais que devem ser analisados diariamente?** (CEOs, investidores, influenciadores do setor, stakeholders) — Se sim, listar nomes ou URLs do LinkedIn. Ex: "Cristina Junqueira, partner X da Kaszek". Posts desses perfis são checados a cada sessão, independente de aparecerem no feed.

Se a resposta for sim para 9 ou 10, coletar a lista completa. Essa lista será salva no perfil e usada para priorização ativa durante o scan do feed.

**Após coletar TODAS as respostas (Blocos 1, 2 e 3)**, gerar e salvar o perfil:

```markdown
# Perfil LinkedIn Commenting: {Nome}

## Identidade
- **Nome:** {nome completo}
- **Cargo:** {cargo}
- **Empresa:** {empresa}
- **Persona pública:** {persona}

## Estratégia
- **Audiência alvo:** {audiência}
- **Temas de autoridade:** {tema 1}, {tema 2}, {tema 3}
- **Tom:** {tom escolhido}
- **Idioma:** {regra de idioma}
- **Meta por sessão:** {número} comentários

## Critérios de prioridade personalizados

### Tier 1 — Máxima prioridade (comentar sempre)
{critérios definidos pelo executivo}

### Tier 2 — Alta prioridade
{critérios definidos pelo executivo}

### Tier 3 — Média prioridade
{critérios definidos pelo executivo}

### Ignorar
- Posts puramente pessoais sem gancho estratégico
- Posts de recrutamento genérico
- Posts muito virais (10k+ likes) onde o comentário se perde — a menos que o tema ou autor seja Tier 1
- Posts com data > 48h

## Monitoramento ativo

### Empresas monitoradas
{lista de empresas cujos colaboradores devem ser priorizados — ou "Nenhuma definida"}

### Perfis monitorados diariamente
{lista de perfis individuais (nome + URL LinkedIn) checados a cada sessão — ou "Nenhum definido"}

## Notas adicionais
{qualquer contexto extra que o executivo queira adicionar}
```

Salvar em: `linkedin-commenting-woba/profiles/{nome-slug}.md`

Confirmar com o usuário: "Perfil criado e salvo! Nas próximas vezes vou carregar automaticamente. Vamos começar a sessão?"

---

## Configuração da sessão (baseada no perfil)

Ao carregar o perfil, extrair automaticamente:

- **META_SESSAO**: número de comentários definido no perfil
- **TEMAS_AUTORIDADE**: lista de temas para priorização
- **TOM**: estilo de comunicação para gerar comentários
- **AUDIENCIA**: para filtrar posts relevantes
- **IDIOMA_REGRA**: como determinar o idioma do comentário

Esses valores guiam toda a execução abaixo.

---

## Workflow completo

> **REGRA FUNDAMENTAL:** Nunca publicar nenhum comentário sem aprovação explícita do usuário. O fluxo é sempre: Escanear → Extrair URNs → Gerar → **REVISAR (com links)** → Publicar.

### Step 1: Abrir o LinkedIn e o feed

Navegar para o feed e aguardar carregar completamente:
```
navigate → https://www.linkedin.com/feed/
```

Aguardar o feed carregar antes de prosseguir.

### Step 2: Identificar posts relevantes e extrair URNs em batch

Rolar o feed para carregar conteúdo suficiente e identificar {META_SESSAO}+ posts relevantes. O objetivo é **extrair todos os URNs necessários de uma só vez** antes de navegar para qualquer post individual — isso economiza contexto e tempo.

**Critérios de prioridade (adaptados do perfil):**

**Tier 1 — Máxima prioridade (comentar sempre que encontrar):**

1. **Tema de autoridade do executivo ({TEMAS_AUTORIDADE})** — Posts diretamente nos temas definidos no perfil. É a área de profundidade real onde o comentário tem autoridade genuína.

2. **CEO ou Founder com audiência relevante** — Posts de CEOs, Co-Founders ou Founders de empresas com tração (especialmente nos setores da {AUDIENCIA}). O comentário fica exposto para toda a rede do autor. Em posts de líderes com 5k+ seguidores, um comentário de qualidade gera visibilidade desproporcional.

**Ideal:** post de CEO/Founder falando sobre um tema de autoridade do executivo — máximo retorno de exposição + relevância temática.

**Tier 2 — Alta prioridade:**
- Posts nos temas adjacentes aos {TEMAS_AUTORIDADE}
- Cargos da {AUDIENCIA} com audiência ativa
- Pesquisas e dados sobre o mercado relevante
- Conexões próximas e stakeholders importantes

**Tier 3 — Média prioridade:**
- Posts de empresas/páginas relevantes com boa tração no tema

**Ignorar:**
- Posts puramente pessoais/emocionais sem gancho estratégico
- Posts de recrutamento genérico
- Posts muito virais (10k+ likes) onde o comentário se perde no volume — a menos que o tema seja central para {TEMAS_AUTORIDADE} ou o autor seja conexão direta
- Posts com data > 48h (janela de engajamento passa)

### Step 2b: Extração batch de URNs do feed (IMPORTANTE)

Antes de navegar para posts individuais, extrair os URNs diretamente do HTML do feed:

```javascript
const html = document.documentElement.innerHTML;
const urns = [...new Set([
  ...(html.match(/urn:li:activity:\d+/g)||[]),
  ...(html.match(/urn:li:ugcPost:\d+/g)||[])
])];
urns.slice(0, 30); // pegar os 30 primeiros para ter folga
```

Se o feed tiver URNs suficientes, usar diretamente para construir as URLs dos posts:
- `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`

Se o feed não retornar URNs suficientes, usar o método de navegação por perfil do autor (Step 3b).

### Step 3: Ler e analisar cada post selecionado

Para cada post (navegar para a URL `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`):
1. Extrair: **autor** (nome + cargo + empresa), **texto completo**, **tema central**, **tese principal**, **idioma do post**
2. Identificar o ângulo estratégico: qual insight o executivo pode adicionar baseado nos {TEMAS_AUTORIDADE}?
3. Registrar o idioma do post — o comentário será gerado respeitando a {IDIOMA_REGRA}

### Step 3b: Extrair link direto via página de atividade (método alternativo)

Usar quando os URNs não estão disponíveis no feed HTML:

```javascript
// 1. Buscar o perfil do autor
// https://www.linkedin.com/search/results/people/?keywords={Nome+Autor}

// 2. Navegar para as atividades do autor
// https://www.linkedin.com/in/{slug}/recent-activity/all/

// 3. Extrair URNs da página
const html = document.documentElement.innerHTML;
const urns = [...new Set([
  ...(html.match(/urn:li:activity:\d+/g)||[]),
  ...(html.match(/urn:li:ugcPost:\d+/g)||[])
])];

// 4. URL final do post
// https://www.linkedin.com/feed/update/urn:li:activity:{ID}/
```

**Fluxo para cada autor:**
1. Search: `https://www.linkedin.com/search/results/people/?keywords={Nome}`
2. Extrair slug via `querySelectorAll('a[href*="/in/"]')`
3. Navegar para `https://www.linkedin.com/in/{slug}/recent-activity/all/`
4. Extrair URNs com o regex acima
5. Navegar para o primeiro URN e verificar conteúdo
6. Se não bater com o post do feed, tentar o segundo ou terceiro URN
7. URL final: `https://www.linkedin.com/feed/update/urn:li:activity:{ID}/`

### Step 4: Gerar os comentários (todos antes de publicar qualquer)

**Princípios de qualidade — adaptados ao {TOM} do perfil:**

- **Tamanho:** 200-350 caracteres no total (NÃO palavras — caracteres). Equivale a 2-3 frases curtas e densas.
- **Estrutura:** 1 frase de validação direta + 1-2 frases de insight real. Sem preâmbulo, sem despedida.
- **Tom:** Seguir rigorosamente o {TOM} definido no perfil. Sem bajulação independente do tom.
- **Conteúdo:** Sempre adicionar perspectiva real conectada aos {TEMAS_AUTORIDADE} do executivo
- **Idioma:** Seguir a {IDIOMA_REGRA}. Regra padrão: usar o idioma do post original. Post em inglês = comentário em inglês.
- **PROIBIDO (sinais de AI que destroem credibilidade):**
  - Em-dash / travessão (—) — nunca usar, substitua por vírgula, dois-pontos ou reescreva a frase
  - Listas com "→" ou "•" dentro do comentário
  - Estruturas simétricas demais ("não é X, é Y" repetido várias vezes)
  - Palavras como "crucial", "fundamental", "robusto", "impactante", "relevante"
  - Qualquer frase que pareça saída de template
- **COM:** acentos corretos no idioma nativo, voz ativa, frases com ritmo variado

**Template mental (não copiar literalmente):**
```
[1 frase direta que valida ou amplia a tese — sem elogio vazio]
[1-2 frases de insight real: dado, framework, implicação prática]
```

**Exemplos de bons comentários por tom:**

*Tom Executivo/direto — PT-BR (~280 chars):*
"O problema nunca foi acesso à tecnologia. É o que vem antes: dado estruturado, problema bem formulado e alguém com autoridade para agir no output. A maioria compra a ferramenta antes de ter a pergunta certa."

*Tom Técnico/profundo — PT-BR (~300 chars):*
"Os dados mostram exatamente isso. A curva de adoção segue o mesmo padrão que vimos em cloud 10 anos atrás: primeiro os early adopters superestimam, depois o mercado corrige e o valor real aparece na camada de operação, não na camada de hype."

*Tom Inspirador/visionário — PT-BR (~260 chars):*
"Daqui a 2 anos essa conversa vai parecer óbvia. O gap real não é tecnologia, é velocidade de adaptação organizacional. Quem começar agora vai definir as regras do jogo."

*Tom Casual/autêntico — PT-BR (~250 chars):*
"Passei exatamente por isso no último trimestre. O que funcionou pra gente foi simplificar absurdamente o primeiro passo. Menos variáveis, mais velocidade de teste. O resto a gente corrigiu no caminho."

*Tom Executivo/direto — EN (~260 chars):*
"This is what separates practitioners from observers. The gap between teams doing this and teams not will compound fast. Most orgs are still debating while a few are already capturing disproportionate value."

*Tom Casual/autêntico — EN (~240 chars):*
"Been seeing this pattern play out in real time. We tested something similar last quarter and the results surprised us. The trick is starting small enough that nobody blocks you but big enough to matter."

**Exemplos de abertura que funcionam (qualquer tom):**

PT-BR:
- "A reprecificação que você descreve é justa."
- "Esse padrão aparece em toda vertical que passa por maturação acelerada."
- "Os números confirmam o que poucos querem admitir:"
- "Vivi exatamente isso na prática."
- "O ponto mais subestimado aqui:"

EN:
- "The pattern you're describing plays out across every maturing vertical."
- "Most teams underestimate this by a wide margin."
- "The numbers confirm what few want to admit:"
- "Seeing this first-hand right now."
- "The most underrated part of this:"

**Exemplos que NÃO funcionam (qualquer tom ou idioma):**
- "Great post! I totally agree..."
- "Ótimo post! Concordo com tudo..."
- "Isso é muito relevante para todos nós..."
- "Thanks for sharing this!"
- "Excelente reflexão!"

### Step 5: REVISAR com o usuário antes de publicar

**Esta etapa é obrigatória. Nunca pular.**

Após gerar todos os comentários E extrair todos os links, apresentar a tabela completa:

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

Aguardar resposta explícita antes de qualquer publicação.

### Step 6: Publicar os comentários aprovados e curtir o post

**Padrão: para cada post aprovado, a sequência é sempre (1) comentar + (2) curtir.**

**CRÍTICO: Usar sempre `execCommand('insertText')` para inserir texto, NUNCA o `type` tool diretamente.** O `type` tool corrompe caracteres acentuados (ã, é, ç, etc.).

#### 6a. Navegar para o post
```
navigate("https://www.linkedin.com/feed/update/urn:li:activity:{ID}/")
```
Aguardar 3 segundos para o post carregar.

#### 6b. Rolar até a barra de ações do post
```
scroll: direction=down, scroll_amount=8
```

#### 6c. Abrir o campo de comentário
```
find("Add a comment placeholder" ou "Adicione um comentário")
→ click no ref encontrado
```
Aguardar o editor Quill expandir.

#### 6d. Inserir o texto com acentos (seletor crítico)

O seletor correto é `.ql-editor[contenteditable="true"]`:

```javascript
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

Verificar com screenshot que o texto apareceu corretamente.

#### 6e. Revelar e clicar no botão "Comentar"
```
scroll: direction=down, scroll_amount=3
find("Comentar button" ou "Post comment button" ou "Comment submit")
→ click no ref encontrado
```

**NÃO usar Tab+Enter para submeter.**

#### 6f. Verificar publicação
Screenshot para confirmar que o comentário foi publicado e não há erros.

#### 6g. Curtir o post (Gostei)

```javascript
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

Screenshot para confirmar o like antes de avançar.

### Step 7: Intervalo entre comentários

**NUNCA usar `computer wait` com duração acima de 5 segundos — desconecta a extensão Claude in Chrome.**

O intervalo natural entre posts já é suficiente (~15-20s de atividade real por post). Após publicar e curtir, navegar diretamente para o próximo.

---

## Gestão de contexto para sessões longas

1. **Extrair todos os URNs antes de navegar** (Step 2b)
2. **Gerar todos os comentários antes de publicar**
3. **Publicar em sequência sem retrocessos**
4. **Registrar o progresso** internamente

---

## Problemas comuns e soluções

### Editor não abre após clicar no placeholder
- Garantir scroll 8 ticks antes de clicar
- Tentar: `document.querySelector('.comment-button')?.click()`

### `.ql-editor[contenteditable="true"]` não encontrado
- Campo de comentário pode não ter sido aberto
- Verificar com screenshot
- Fallback: `document.querySelectorAll('[contenteditable="true"]')`

### Texto sem acentos ou corrompido
- **Causa:** Uso do `type` tool
- **Fix:** Sempre usar `document.execCommand('insertText', false, texto)`

### Botão "Comentar" não encontrado
- Rolar mais 3-5 ticks
- Usar `find` com termos em EN: "Post comment", "Submit comment"

### Editor perde foco
- Chamar `el.focus()` imediatamente antes do `execCommand`

### Modal/popup interfere
- Fechar primeiro: `document.querySelector('[aria-label="Dismiss"]')?.click()`

### URN não encontrado via feed
- Aumentar scroll antes de extrair HTML
- Usar método alternativo via página de atividades do autor (Step 3b)

### Limite de rate
- Parar sessão imediatamente
- Aguardar 10-15 minutos
- Reduzir comentários por sessão naquele dia

---

## Relatório pós-sessão

```
## Sessão de Comentários LinkedIn
Data: [data]
Executivo: [nome do perfil]
Total comentado: [N]/{META_SESSAO} posts

| # | Autor | Tema | Comentário (preview) | Status |
|---|-------|------|----------------------|--------|
| 1 | [nome] | [tema] | [primeiras 50 chars...] | 💬✅ 👍✅ |
...

Próxima sessão sugerida: [data/hora]
```

---

## Notas de segurança

- O usuário autenticado no LinkedIn é o responsável — esta skill apenas automatiza ações que ele faria manualmente
- Não criar conteúdo falso, enganoso ou que não represente a visão real do executivo
- Em caso de dúvida sobre o tom ou posição, pausar e confirmar com o usuário antes de postar
- Respeitar limites de engajamento do LinkedIn (máx. 15 comentários/hora recomendado)
- Nunca usar `computer wait` acima de 5 segundos — desconecta a extensão
- Perfis salvos contêm apenas informação pública (nome, cargo, temas) — nenhum dado sensível
