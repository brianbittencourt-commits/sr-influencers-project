# LinkedIn Algorithm 2026 — Update Pack

**Status:** ATIVO — v2026.05 vigente desde 2026-05-24 (aprovado pelo Brian)
**Versão atual:** 2026.05 | **Data:** 24 de maio de 2026
**Versão anterior:** 2026.04 (23 de abril) — substituída por esta
**Aplicável a:** Brian Bittencourt (piloto), Roberta Vasconcellos (replicação), Pedro/Lorena/Rodrigo (Top Voice Engine), 20 operadores AE/CSM (Social Selling OS)
**Fontes:** Algorithm Insights 2026 (van der Blom 1.8M posts), Socialinsider 1.3M posts, AuthoredUp, Buffer 45M posts, Originality.ai, Eeblman LinkedIn 2025, Microsoft/LinkedIn FY2025, **Entrepreneur 19/mai/2026 — entrevista Laura Lorenzetti, VP & Executive Editor LinkedIn (rollout dos classificadores "AI solving AI")**

---

## 🛡️ Sumário das mudanças v2026.05 vs v2026.04

| Item | v2026.04 (abr) | v2026.05 (mai) | Por quê |
|---|---|---|---|
| **Post Scoring — Humanização** | 10% | **20%** | Custo de cair no classificador subiu (rollout em produção) |
| **Post Scoring — Hook quality** | 15% | **5%** | Hooks no padrão LLM ("Most people get X wrong") são exatamente o que o classificador caça. Peso saiu para humanização. |
| **Filtro Anti-Slop em commenting** | Apenas linguagem | **Linguagem + cadência + volume + variação** | Lorenzetti confirmou: classificador olha cadência/frequência, não só texto |
| **Cadência commenting** | 15 em sessão de 30-45 min | **15 distribuídos em 3 janelas (manhã/meio-dia/tarde), 75-90 min total** | Rajada é red flag direta |
| **Construções espelhadas** | Não listado explicitamente | **Banidas:** "não é X, é Y", "more than X, it's Y" etc. | Fingerprint claro de LLM |
| **"Resumo do post" em comentário** | Não banido explicitamente | **Banido absoluto** | Padrão #1 detectado pelo classificador |
| **Aberturas-cliché** | Lista parcial | **Lista expandida** ("Most people get X wrong", "Here's a lesson I learned", "Spot on" etc.) | Patterns conhecidos do classificador |
| **Variação de tamanho em commenting** | Não exigido | **Obrigatório:** misturar curtos (~100 chars) com médios (300+) | Uniformidade de tamanho é red flag |
| **Anti-padrão de escala Social Selling** | Não existia | **Nova seção** (Volume Woba/dia, cluster temporal, tema repetido) | 20 operadores rodando a mesma skill = pattern detectável |

## Estado de execução (atualizado 23/abr/2026)

| Iniciativa | Status |
|---|---|
| Skill `linkedin-commenting` atualizada (matriz 50/30/20 + protocolo AI) | ✅ Patched — .skill em `/03-LinkedIn/Skills/linkedin-commenting-v2026.skill` |
| Post Scoring 2026 ativado como gate obrigatório | ✅ ATIVO — todo post passa pelo checklist mínimo 75/100 antes de publicar |
| A/B 30 dias de cadência (3x/semana vs. baseline) | ✅ Iniciado — review automático agendado para 2026-05-23 |
| Protocolo de humanização AI obrigatório | ✅ ATIVO — aplicar em 100% dos outputs (posts + comentários) |
| Playbook Brian — Addendum 2026 | ✅ Entregue (docx) |
| Playbook Roberta — Addendum 2026 | ✅ Entregue (docx) |

---

## 1. O que morreu vs. o que domina em 2026

O algoritmo moveu de **volume + atenção rápida** para **profundidade + sinal de valor guardado**. Três mudanças sísmicas:

| Morreu (jogo de 2019–2024) | Domina em 2026 |
|---|---|
| Comentar qualquer coisa. Volume vence. | Comentários 15+ palavras. Threads geram +240% de alcance. |
| Likes determinam tudo. | 1 save = 5x mais alcance que 1 like. |
| Poste diariamente para ser visto. | 7x por semana pode matar o alcance. |
| Texto curto. Fast scroll wins. | Carrosséis = 7% de engajamento. 196% > vídeo. |
| Página de empresa distribui. | Perfis pessoais = 561% mais alcance. |
| Ir amplo para viralizar. | Ir estreito para crescer. |
| IA escala sem custo de alcance. | IA detectada = -30% alcance, -55% engajamento. |

Alcance médio de página de empresa em 2026: **1,6%**. Se você só posta pela empresa, está falando sozinho.

---

## 2. Nova hierarquia de sinais (o que o algoritmo realmente mede)

Em ordem de peso:

1. **Saves** — 5x mais alcance que likes. Sinal de valor duradouro.
2. **Dwell Time** — Fator #1. Medido por interação visível. Posts que prendem leitor ranqueiam mais.
3. **Comentários 15+ palavras** — Só contam se geram thread (resposta do autor ou terceiros).
4. **Compartilhamentos** — Amplifica fora da rede.
5. **Cliques "ver mais"** — Sinal direto da qualidade do hook.
6. **Likes** — Sinal menor e isolado. Não carrega o post sozinho.

**Implicação prática:** todo post precisa ser engenheirado para saves e dwell time primeiro. Likes são consequência, não objetivo.

---

## 3. Protocolo de Humanização AI (obrigatório)

Custo de AI detectada: **-30% alcance e -55% engajamento**. Detectores (Originality.ai, Buffer, Linkedin interno) estão cada vez melhores.

**Uso permitido de AI:**
- Pesquisa e estruturação de ideia
- Rascunho inicial de primeira passada
- Validação de dados e referências

**Obrigatório antes de publicar:**
- [ ] Reescrever o parágrafo de abertura com voz pessoal (primeira pessoa, opinião concreta, vocabulário próprio)
- [ ] Remover todos os em-dash (—) — substituir por vírgula, dois-pontos ou reescrever
- [ ] Remover palavras-sinal de AI: *crucial, fundamental, robusto, impactante, relevante, empoderador, transformador*
- [ ] Remover estruturas simétricas repetidas ("não é X, é Y" 3x no mesmo texto)
- [ ] Quebrar o ritmo: misturar frases curtas e longas, evitar cadência uniforme
- [ ] Injetar pelo menos 1 detalhe específico e pessoal (número real, nome de empresa, data, experiência vivida)
- [ ] Ler em voz alta — se soar como relatório corporativo, reescrever

**Regra final:** se um detector de AI marcar > 30%, reescrever antes de publicar.

---

## 4. Matriz de Formato de Post

Prioridade por ROI algorítmico em 2026:

| Formato | Engajamento médio | Quando usar |
|---|---|---|
| **Carrossel** | 7% (196% > vídeo) | Framework, checklist, case study, série de insights. Primeira escolha para content denso. |
| **Texto puro** | Alto dwell time se >800 chars com estrutura | Opinião, storytelling, reflexão executiva. Evitar paredão. |
| **Documento (PDF)** | Similar ao carrossel | Deep-dives, relatórios, playbooks curtos. |
| **Vídeo curto** | Cai em 2026 | Quando voz/rosto agregam (casos raros). |
| **Link externo** | Penalizado | Postar link só no 1º comentário. |
| **Imagem única** | Baixo | Evitar, exceto com citação forte. |

**Novo default para Brian:** carrossel > texto denso > link.

---

## 5. Cadência e Frequência

Antes: "poste todo dia". Agora: **3–4 posts por semana de alta densidade**.

- 7 posts/semana canibaliza seu próprio alcance (algoritmo distribui menos de cada um)
- 3 posts/semana de altíssima qualidade performa melhor que 7 medianos
- Intervalo mínimo entre posts: 24h (idealmente 36–48h para dar tempo do 1º acumular dwell time)
- Janela dourada: Terça, Quarta, Quinta manhã (América Latina 7h–9h)

**Commenting é o único canal que ainda recompensa volume** — desde que seja volume de substância (15+ palavras, formato de matriz 50/30/20 descrito abaixo).

---

## 6. Matriz de Fechamento de Comentários (50/30/20)

Atualização crítica pra skill `linkedin-commenting`. Thread gera +240% alcance, mas 100% thread-bait vira fórmula.

### Distribuição ideal por sessão de 15 comentários:

**~50% — Thread-bait (7–8 comentários)**
Termina com provocação específica ou pergunta ancorada em caso concreto. NUNCA "o que você acha?". A pergunta força o autor (ou outro comentarista) a voltar com dado.

Exemplos:
- "Já vi esse padrão em SaaS B2B com ticket > $50k. Você vê o mesmo em self-serve?"
- "Meu time rodou isso por 90 dias e o número bateu diferente. Qual tua leitura quando o CAC payback passa de 18 meses?"
- "Faz sentido em enterprise. Em PLG puro você ajustaria qual variável primeiro?"

**~30% — Autoridade declarativa (4–5 comentários)**
Fecha o argumento com insight denso, dado ou framework. Não abre thread, mas posiciona Brian como voz de referência.

Exemplo:
> "O problema nunca foi acesso à tecnologia. É o que vem antes: dado estruturado, problema bem formulado e alguém com autoridade para agir no output. A maioria compra a ferramenta antes de ter a pergunta certa."

**~20% — Ampliação (2–3 comentários)**
Adiciona camada à ideia do autor com dado novo ou framework complementar. Nem abre nem fecha — conecta e expande.

Exemplo:
> "Isso bate com o que a Elena Verna chama de 'growth loops de retenção'. O corolário pouco discutido é que a mesma alavanca que retém também comprime CAC no mesmo ciclo."

**Regra de ouro:** nunca usar o mesmo padrão duas vezes seguidas na mesma sessão. Variação dos três formatos = autenticidade de voz humana.

---

## 7. CTA: Save-First, não Like-First

Saves valem 5x likes no novo algoritmo. Todo post de alto valor precisa ter CTA explícito de save.

**CTAs que funcionam (modelo para copiar):**
- "Salva isso pra não perder."
- "Guarda esse framework antes de começar seu próximo planejamento."
- "Se você gerencia [X], salva esse checklist."
- "Vale imprimir e colar na parede do time de [Growth/Revenue]."

**CTAs que morreram:**
- "Curte se concorda"
- "Comente abaixo"
- "Compartilha com seu time" (só funciona se for valor realmente compartilhável)

---

## 8. Hook projetado para "ver mais"

Clique em "ver mais" virou sinal explícito de qualidade do hook. As 2 primeiras linhas precisam:

1. Prometer algo específico e não-óbvio
2. Gerar uma pergunta aberta na cabeça do leitor
3. Ter tensão ou contradição visível

**Exemplos de hook que forçam clique:**
- "Cortei 40% do meu orçamento de mídia paga em 90 dias. Receita cresceu."
- "7 em cada 10 times de RevOps que conheço estão medindo a métrica errada. Nenhum percebe."
- "O maior problema do seu funil não está no topo. Está num lugar que seu dashboard não mostra."

**Hook que morre no feed:**
- "Nós vivemos em uma era de transformação..."
- "Tenho pensado muito sobre..."
- "Aqui vai uma reflexão importante..."

---

## 9. Nicho: "ir estreito para crescer"

O algoritmo premia profundidade temática. Perfis que batem **2–3 temas dominantes** superam perfis multi-tema.

**Recomendação para Brian:**
- **Dobrar em Growth + AI** como tema primário único (70%)
- **Future of Work / Workplace** como secundário (20%) — mantém conexão com Woba
- **Pessoal / Bastidores** (10%) — humaniza sem diluir

A tentação de postar "liderança", "carreira", "produtividade" genéricos precisa ser cortada. Cada post fora dos 3 territórios corrói o sinal temático.

**Teste de proposta:** rodar 90 dias com foco único em **Growth + AI** (80% dos posts) e medir se saves + dwell time sobem.

---

## 10. Post Scoring 2026.05 (checklist pré-publicação) 🛡️ ATUALIZADO MAIO/2026

Antes de qualquer post ir ao ar, passar por este gate:

| Sinal | Peso v2026.05 | Mudou? | Checar |
|---|---|---|---|
| Save-ability | 30% | = | Tem framework nomeável, checklist ou template que alguém queira guardar? |
| Dwell time | 25% | = | Exige leitura completa? Tem estrutura que segura atenção? |
| Thread-ability | 20% | = | O post provoca discussão? Tem ângulo opinionado que gera réplica? |
| **Humanização** | **20%** | **↑ de 10%** | Passou todo o filtro anti-slop v2026.05 (banimentos + evidências + teste de voz humana)? |
| **Hook quality** | **5%** | **↓ de 15%** | As 2 primeiras linhas têm detalhe específico, **sem cair em patterns LLM** ("Most people get X wrong", "Here's a lesson…")? |

Mínimo para publicar: **75/100**. Abaixo disso, reescrever ou arquivar.

**Por que humanização subiu de 10% para 20%:** rollout dos classificadores "AI solving AI" em maio/2026 confirmou que o custo de cair é -30% alcance / -55% engajamento, e a probabilidade subiu. O peso reflete o novo risco.

**Por que hook desceu de 15% para 5%:** os hooks chamativos no padrão LLM são exatamente os patterns que o classificador foi treinado para detectar. Hook genérico agora é negativo, não positivo. O peso saiu para humanização porque um hook bom DENTRO de um post humano vale; um hook "perfeito" em um post genérico empurra para o classificador.

### 🛡️ Filtro Anti-Slop v2026.05 (gate adicional para qualquer post)

Antes de pontuar humanização, validar:

**Banimentos absolutos:**
- Em-dashes (`—`)
- Construções espelhadas ("não é X, é Y", "more than X, it's Y", "it's not just X, it's Y")
- Aberturas-cliché ("Most people get X wrong", "Here's a lesson I learned", "Tenho pensado muito sobre", "Nós vivemos em uma era de transformação", "Spot on", "Concordo plenamente")
- Palavras-sinal vazias (crucial, fundamental, robusto, impactante, relevante, empoderador, transformador, essencial, estratégico vazio)

**Evidências obrigatórias (mínimo 2 das 5):**
- Número/dado concreto
- Nome próprio (pessoa, empresa, ferramenta, framework)
- Cena específica (timeline, evento, projeto)
- Contra-exemplo ou afirmação contra senso comum
- Pergunta direta provocativa ancorada em case real

**Teste de voz humana:**
- Leitura em voz alta sem soar a relatório corporativo
- Ritmo variado (frases curtas + longas)
- Voz ativa
- Sem listas simétricas sem voz própria

---

## 11. Diff pra skill `linkedin-commenting`

Esta seção é o patch pronto para aplicar na skill via skill-creator. Localização do arquivo: `/sessions/exciting-determined-einstein/mnt/.claude/skills/linkedin-commenting/SKILL.md`

### Substituir o bloco "PROIBIDO (sinais de AI que destroem credibilidade)":

**ANTES:**
```
- **PROIBIDO (sinais de AI que destroem credibilidade):**
  - Em-dash / travessão (—) — nunca usar, substitua por vírgula, dois-pontos ou reescreva a frase
  - Listas com "→" ou "•" dentro do comentário
  - Estruturas simétricas demais ("não é X, é Y" repetido várias vezes)
  - Palavras como "crucial", "fundamental", "robusto", "impactante", "relevante"
  - Qualquer frase que pareça saída de template
- **COM:** acentos corretos no idioma nativo, voz ativa, frases com ritmo variado
```

**DEPOIS:**
```
- **PROIBIDO (sinais de AI que destroem credibilidade):**
  > Custo real em 2026 (van der Blom, 50M+ posts): AI detectada = -30% alcance, -55% engajamento. Isso não é margem de erro, é punição algorítmica.
  - Em-dash / travessão (—) — nunca usar, substitua por vírgula, dois-pontos ou reescreva a frase
  - Listas com "→" ou "•" dentro do comentário
  - Estruturas simétricas demais ("não é X, é Y" repetido várias vezes)
  - Palavras como "crucial", "fundamental", "robusto", "impactante", "relevante", "empoderador", "transformador"
  - Abertura genérica: "Great insight!", "Excelente ponto", "Concordo plenamente"
  - Fechamento neutro: "Obrigado por compartilhar", "Vale a reflexão"
  - Qualquer frase que pareça saída de template
- **COM:** acentos corretos no idioma nativo, voz ativa, frases com ritmo variado, ponto de vista opinionado
```

### Adicionar nova subseção após "Template mental" e antes dos "Exemplos PT-BR":

```
### Matriz de fechamento (padrão algoritmo 2026)

Contexto: comentários que geram thread têm +240% alcance (van der Blom, 2025). Mas se todo comentário vira "e você, o que acha?", vira fórmula genérica e perde densidade. Distribuição ideal por sessão de 15 comentários:

- **~50% — Thread-bait (7–8 por sessão):** termina com provocação específica ou pergunta ancorada em caso concreto. A pergunta NUNCA é "o que você acha?" — é algo que força o autor (ou outro comentarista) a voltar com dado.
  - "Já vi esse padrão em SaaS B2B com ticket > $50k. Você vê o mesmo em self-serve?"
  - "Meu time rodou isso por 90 dias e o número bateu diferente. Qual tua leitura quando o CAC payback passa de 18 meses?"
  - "Faz sentido em enterprise. Em PLG puro você ajustaria qual variável primeiro?"

- **~30% — Autoridade declarativa (4–5 por sessão):** fecha o argumento com insight denso, dado ou framework. Não abre thread, mas posiciona Brian como voz de referência.
  - Exemplo: "O problema nunca foi acesso à tecnologia. É o que vem antes: dado estruturado, problema bem formulado e alguém com autoridade para agir no output. A maioria compra a ferramenta antes de ter a pergunta certa."

- **~20% — Ampliação (2–3 por sessão):** adiciona camada à ideia do autor com dado novo ou framework complementar. Nem abre nem fecha — conecta e expande.
  - Exemplo: "Isso bate com o que a Elena Verna chama de 'growth loops de retenção'. O corolário pouco discutido é que a mesma alavanca que retém também comprime CAC no mesmo ciclo."

**Regra de ouro:** nunca usar o mesmo padrão duas vezes seguidas na mesma sessão. Variação dos três formatos = autenticidade de voz humana.
```

---

## 12. Próximos passos de execução — v2026.05 (Maio/2026)

Status pós-aprovação de 24/mai/2026 (Brian aprovou "aplica tudo" após release do artigo do LinkedIn):

1. ✅ **Skill `linkedin-commenting` v2026.05** entregue em `/03-LinkedIn/Skills/linkedin-commenting-v2026.05-SKILL.md` — pronto para aplicar via skill-creator
2. ✅ **Skill `linkedin-commenting-roberta` v2026.05** entregue em `/03-LinkedIn/Skills/linkedin-commenting-roberta-v2026.05-SKILL.md` — perfil CEO, régua mais conservadora
3. ✅ **Skill `linkedin-commenting-woba` v2026.05** entregue em `/03-LinkedIn/Skills/linkedin-commenting-woba-v2026.05-SKILL.md` — versão escala (20 AEs/CSMs Social Selling OS)
4. ✅ **Skill `post-factory` v2026.05** entregue em `/03-LinkedIn/Skills/post-factory-v2026.05-SKILL.md` — fábrica de posts do Social Selling OS, nasce com anti-slop embutido
5. ✅ **Post Scoring 2026 atualizado** — humanização 10→20, hook 15→5
6. ✅ **Memória persistente** atualizada — `project_linkedin_ai_slop_enforcement_may_2026.md` no auto-memory

**Pendências críticas (próximos 7 dias):**

- **Aplicar as 4 skills v2026.05 via skill-creator** — SKILL.md das versões instaladas são read-only no Cowork, precisa rodar skill-creator com os artefatos entregues
- **Comunicar mudança aos 5 executivos do Top Voice Engine** (Brian, Roberta, Pedro, Lorena, Rodrigo) — workshop de 30min para alinhamento
- **Ativar `post-factory` antes do Go-Live do Social Selling OS em 01/jun** — esse é o caminho crítico
- **Rodar virality report comparativo da v2026.04** (A/B de 30 dias original) — esperado em 23/mai, atrasou 24h, próxima janela 25/mai

**Pendências de médio prazo (próximos 30 dias):**

- Avaliar se 8 comentários/dia para AE/CSM é o número certo (Social Selling OS) ou se cabe escalar para 10–12 sob a nova régua anti-slop
- Avaliar criação de uma skill `post-quality-audit` que roda nos primeiros 30 dias de cada operador novo do Social Selling OS, dando feedback automatizado
- Monitorar se LinkedIn endurece ainda mais o classificador nos próximos meses (Lorenzetti foi clara: "AI slop is just the latest problem. We'll keep paying attention.")

---

## Fontes

- Algorithm Insights 2026 — Richard van der Blom (1.8M posts analisados)
- Socialinsider LinkedIn Report 2026 (1.3M posts)
- AuthoredUp Performance Study 2026
- Buffer Social Benchmarks 2026 (45M posts)
- Originality.ai AI Detection Report (janeiro 2026)
- Eeblman LinkedIn 2025
- Microsoft/LinkedIn FY2025 Earnings
